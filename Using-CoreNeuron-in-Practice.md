# Why/When to use CoreNEURON?
* If your simulation doesn't fit in the memory
* If you want to run simulation faster!

# How to enable CoreNEURON in the simulation config file?
The parameter [target-simulator](https://sonata-extension.readthedocs.io/en/latest/sonata_simulation.html#target-simulator) in the simulation config file specifies which simulator to run, “NEURON” or “CORENEURON”, in this [example](https://github.com/BlueBrain/neurodamus/blob/41eb662c98d5c8d5e1e61f54a918aa0516fb5052/tests/simulations/usecase3/simulation_sonata_coreneuron.json#L8):
```
{
  ...

  "target_simulator": "CORENEURON",

  ...
}
```

# Multi-step CoreNEURON Execution
CoreNEURON uses 7x less memory compared to NEURON. This means, we can simulate 7x larger networks on same compute nodes if CoreNEURON is used instead of NEURON. If you want to simulate such large networks and are getting "Out of memory" errors, we suggest you use multi-step execution which runs model building phase with X number of steps, and then continue the simulation with CoreNEURON.

You can choose X based on circuit size : for example, Let's say you can simulation 100k cells on 16 nodes. If you want to simulation 200k on same 16 nodes, you should use X = 2. The command line option `--modelbuilding-steps` is used to set the number of steps, with default value 1. 
```
srun dplace special -mpi -python $NEURODAMUS_PYTHON/init.py --configFile=simulation_config.json --modelbuilding-steps=2
```
**Note:** `--modelbuilding-steps` works only with CoreNEURON. If the NEURON simulator is chosen, this option is disabled and you will see a warning in the log
```
[WARNING] IGNORING ModelBuildingSteps since simulator is not CORENEURON
```

# Using Save-Restore for long running simulations
If you would like to run very long simulations or would like to re-use part of the simulation to bootstrap other simulations, you can use save-restore feature of NEURON/CoreNEURON with the help of command line options 
```
>neurodamus --help
neurodamus

    Usage:
        neurodamus <ConfigFile> [options]
        neurodamus --help

    Options:
        ...
        --save=<PATH>           Path to create a save point to enable resume.
        --save-time=<TIME>      The simulation time [ms] to save the state. (Default: At the end)
        --restore=<PATH>        Restore and resume simulation from a save point on disk
        ...

```

Without Save-Restore, the workflow of full simulation looks like following:

![image](https://github.com/user-attachments/assets/969e1501-d996-4a56-9b33-58bf86f51b6f)

In the above workflow we are using CoreNEURON to run full simulation workflow for simulation of 3000 msec. 

Let's assume that we want to break this simulation in three parts, each of 1000 msec. In this case, the overall workflow of the simulation is shown in below figure:

* Part I : We specify `tstop` as 1000 msec in the `run` section of simulation config file and introduced the command line option `--save=<path_x/output/checkpoint>`. The save option tells simulator to save the state of simulation at the end of specified `tstop` in the provided directory (in this case checkpoint directory which must be under `output_dir` directory i.e. output here).
```
srun <srun params> special -mpi -python $NEURODAMUS_PYTHON/init.py --save=<path-x>/output/checkpoint
```
* Part II : We specify `tstop` as 2000 msec and introduced the command line option `--restore=<path-x/output/checkpoint>`. The restore option tells simulator to restore the state of simulation from the specified directory (<path-x>/output/checkpoint in this case). As we are restoring from previous simulation state, simulation will start from 1000msec and will continue till 2000 msec. As we have also specified `--save=<path-y>/output/checkpoint` in the command line, the simulator will save the state of simulation at 2000 msec in `<path-y>/output/checkpoint` directory.
```
srun <srun params> special -mpi -python $NEURODAMUS_PYTHON/init.py --restore=<path-x>/output/checkpoint --save=<path-y>/output/checkpoint
```
* Part III : This is the last step of the simulation. We are now restoring simulation from <path-y>/output/checkpoint directory (i.e. from 2000 msec) and continuing simulation until 3000 msec. As there won't be further simulations, we are not saving the state of simulation at 3000 msec.
```
srun <srun params> special -mpi -python $NEURODAMUS_PYTHON/init.py --restore=<path-y>/output/checkpoint
```
![image](https://github.com/user-attachments/assets/9675c6e7-4695-459d-b89d-c1dbf3843221)

**Important Note:**

* Save directory must be immediate sub-directory of `output` directory
* The data folder `coreneuron_input` directories are necessary for subsequent simulations. So do not remove coreneuron_input directories until you finish all simulations.
* `coreneuron_input folder` will be automatically deleted at the end of the last restore.

# CoreNEURON Direct Execution Guide

While CoreNEURON is typically launched through NEURON/Neurodamus, it's possible to run it directly once the model is instantiated. This is particularly useful for debugging or testing CoreNEURON-specific features.

## Preparing the Model

There are two ways to prepare the model for direct CoreNEURON execution:

### Option 1: Full Simulation with --keep-build

Run a normal simulation but keep the intermediate files (normally deleted after simulation):
```
srun special -mpi -python $NEURODAMUS_PYTHON/init.py --configFile=simulation_config.json --keep-build
```
This will:
- Instantiate the model
- Run the simulation with CoreNEURON
- Keep the `coreneuron_input` directory and configuration files

### Option 2: Model Instantiation Only

Only instantiate the model without running CoreNEURON:
```
srun special -mpi -python $NEURODAMUS_PYTHON/init.py --configFile=simulation_config.json --simulate-model=OFF
```
This will:
- Instantiate the model
- Generate `coreneuron_input` directory and configuration files
- Skip the actual simulation

## Running CoreNEURON Directly

Once you have the `coreneuron_input` directory, you can run CoreNEURON directly:
```
srun special-core --mpi -d coreneuron_input --mpi-lib /path/to/neuron/lib/libcorenrnmpi_mpich.so --read-config ./sim.conf
```
### Key Parameters:

- `--datpath` or `-d`: Path to CoreNEURON datafiles (defaults to `coreneuron_input` in current directory)
- `--mpi`: Enable MPI support
- `--mpi-lib`: Path to CoreNEURON MPI library (required for dynamic MPI support)
- `--read-config`: Read simulation parameters from config file (required for reports)

The `sim.conf` file is automatically generated by Neurodamus in the output directory and contains all necessary simulation parameters.

## Notes

- The `coreneuron_input` directory contains all intermediate files needed for CoreNEURON execution
- You can rerun CoreNEURON as many times as needed without regenerating the model
- The MPI library path typically looks like: `/path/to/neuron/lib/libcorenrnmpi_<mpi_flavor>.so`

# FAQ
* Simulation is terminating with "Out of Memory" error on KNL

Skylake nodes have 384GB per node of DRAM whereas KNLs have only 96GB of memory. Hence, your simulation may not run on KNL if you are using same number of node as Skylake partition. You can increase number of nodes on KNL with an extra slurm job script option "#SBATCH --qos=bigjob" and increase node count up to 96 nodes.

* What are expected performance improvements?

This depends on model but here are some examples and execution time comparisons:

  * Simulation of 400 cells for 200 msec (from András Ecker):
    * On single Skylake node : SpeedUp 4.5x
    * On single KNL node : SpeedUp 5.9x

  * Simulation of 400 cells for 400 msec (from Oren Amsalem):
    * On single Skylake node : SpeedUp 4.8x
    * On single KNL node : SpeedUp 9.7x


