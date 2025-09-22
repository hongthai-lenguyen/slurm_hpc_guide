# **Part I: Core Concepts**
## **1. HPC Ecosystem and Slurm’s Role**
### **Login vs Compute Nodes**
- **Login nodes**: For preparation only (editing files, compiling code, submitting jobs). **Never run heavy computation here.**
- **Compute nodes**: Dedicated servers for running computational tasks. Accessed only via the scheduler.
### **Slurm as the Scheduler**
- **Slurm (Simple Linux Utility for Resource Management)** = _brain of the cluster_.
- Main functions:
    1. **Resource Allocation** – assigns CPUs, GPUs, memory, etc.
    2. **Execution Framework** – launches and monitors tasks.
    3. **Queue Management** – organizes jobs efficiently.
---
## **2. Anatomy of a Slurm Allocation**
- **Node**: Physical computer in the cluster.
- **Partition (Queue)**: Group of nodes (e.g., GPU nodes, high-memory nodes) with policies and limits.
- **Job**: Request for resources to run a script or command.
- **Job Step**: Sub-task inside a job (launched with `srun`).
### **Core vs CPU vs Task**
- **Core**: Physical processor unit.
- **CPU (Slurm definition)**: Logical hardware thread (hyperthreading may double visible CPUs).
- **Task**: An OS process (e.g., MPI rank).
> [!NOTE] ⚠️ Common Pitfall
.- OpenMP program with 16 threads → `--ntasks=1 --cpus-per-task=16`.
>- Wrong usage (`--ntasks=16`) → runs 16 independent copies, not threaded execution.

---
# **Part II: Command Line**
## **2.1. Submitting and Running Jobs**
- **`sbatch`:** The primary command for submitting a non-interactive batch script for later execution. Example:  
    - `sbatch my_job_script.sh`. Upon successful submission, this command returns a unique job identifier, called the `jobID`.  
- **`srun`:** A versatile command with two main purposes: (1) launching parallel tasks _within_ a batch script, acting as the bridge between Slurm's resource allocation and your application ; and (2) submitting an  
    - _interactive_ job directly from the command line for debugging or testing.  
- **`salloc`:** Used to request a resource allocation for an interactive session without immediately launching a specific command. After the resources are allocated, the user must `ssh` into the allocated node to begin work. This command is useful for complex interactive sessions that require multiple setup steps.  
## **2.2. Monitoring the System and Queue**
- **`sinfo`:** Provides an overview of the cluster's status, displaying information about partitions and the nodes within them. Useful options include  
    - `-p <partition>` to filter by partition and `-N -l` to view detailed information for each node.
- **`squeue`:** The main tool for monitoring the job queue. By default, it displays all running and pending jobs. To use it effectively, master the following options:  
    - `--me` or `-u <username>`: Show only your own jobs.  
    - `-p <partition>`: Filter jobs by partition.  
    - `--start`: Display the estimated start time for pending jobs.  
## **2.3. Managing Your Jobs**
- **`scancel`:** Used to cancel jobs, whether they are running or pending. This command can target a specific `jobID` (`scancel 12345`), all jobs of a user (`scancel -u <username>`), or jobs based on name or status.  
- **`scontrol`:** A powerful command for both viewing detailed information and modifying job parameters.
    - **View information:** `scontrol show job <jobID>` provides an extremely detailed report on the configuration, allocated resources, and status of a job. This is the primary tool for in-depth diagnostics.  
    - **Modify:** Can be used to `hold` and `release` pending jobs, or `update` certain parameters of a queued job (e.g., time limit).  
## **2.4. Reviewing Job History and Performance**
- **`sacct`:** The command used to query Slurm's accounting database to retrieve information about completed (or running) jobs. This command is essential for post-run analysis, debugging failed jobs, and checking resource utilization efficiency. Basic usage includes  
    `sacct -j <jobID>` and filtering by status (`-s FAILED`) or time (`--starttime YYYY-MM-DD`).  
## **2.5. Reference Table**

| **Command** | **Core Function**                                             | **Common Usage Example**                          |
| ----------- | ------------------------------------------------------------- | ------------------------------------------------- |
| `sbatch`    | Submit a batch script for non-interactive execution.          | `sbatch my_script.sh`                             |
| `squeue`    | View the status of jobs in the queue.                         | `squeue --me --start`                             |
| `scancel`   | Cancel a pending or running job.                              | `scancel 1234567`                                 |
| `sinfo`     | View the status of partitions and nodes in the cluster.       | `sinfo -p gpu -N -l`                              |
| `srun`      | Run an interactive job or launch a parallel step in a script. | `srun --pty -p debug -t 1:00:00 bash`             |
| `scontrol`  | View detailed information or modify a pending job.            | `scontrol show job 1234567`                       |
| `sacct`     | View accounting data for completed jobs.                      | `sacct -j 1234567 -o JobID,State,ExitCode,MaxRSS` |

---
# **Part III: The Art of Writing Batch Scripts**

## **3.1. Structure of a Job Submission Script**
A Slurm batch script follows a standard structure:
1. **Shebang:** The first line of the script must be a shebang, specifying the interpreter that will execute the script, e.g., `#!/bin/bash`.  
2. **Slurm Directives (`#SBATCH`):** Immediately following the shebang is a block of Slurm directives. Each directive begins with `#SBATCH` and defines a resource request or an option for the job. Slurm will only read these directives at the beginning of the script; it will stop when it encounters the first executable command line that is not a comment or a directive.  
3. **Script Body:** The rest of the script contains standard shell commands, such as `module load` to load necessary software environments, setting environment variables, and finally, the command line to execute the main application. For parallel jobs, this command is often preceded by  `srun`.

## **3.2. Requesting Resources: The `#SBATCH` Directives**
The `#SBATCH` directives are the language users employ to describe precisely what their job needs. Understanding the most important directives is key to efficient resource utilization.
- **Job Identification:**
    - `--job-name=<name>` (short: `-J`): Sets a recognizable name for the job.  
    - `--output=<file>` (`-o`): Redirects standard output to a file.  
    - `--error=<file>` (`-e`): Redirects standard error to a file.  
    - To prevent jobs from overwriting each other's log files, wildcards like `%j` (replaced with `jobID`) and `%a` (replaced with the job array `taskID`) can be used in the filename.
>[!Example]  **Example:**
>`--output=job_%j_%a.out`.
- **Compute Resource Allocation:**
    - `--nodes=<N>` (`-N`): Requests a specific number of nodes.  
    - `--ntasks=<n>` (`-n`): Requests the total number of tasks for the entire job.  
    - `--ntasks-per-node=<n>`: Requests a number of tasks on each node.  
    - `--cpus-per-task=<c>` (`-c`): Requests a number of "CPUs" (usually hardware threads) for each task. The interaction between these directives will be clarified in Part IV.  
- **Memory:**
    - `--mem=<size>`: Requests a certain amount of memory per node (e.g., `--mem=16G` for 16 Gigabytes).  
    - `--mem-per-cpu=<size>`: Requests a certain amount of memory for each allocated "CPU".  
    - An important rule is to use only one of these two directives in a script to avoid conflicts. Requesting too much memory is a common cause of long wait times.  
- **Time:**
    - `--time=<D-HH:MM:SS>` (`-t`): Sets the maximum run time limit for the job (D-days, HH-hours, MM-minutes, SS-seconds).  
- **Notifications:**
    - `--mail-type=<type>`: Sends an email notification when events occur. Common `type`s are `BEGIN`, `END`, `FAIL`, `ALL`.  
    - `--mail-user=<email>`: The email address to receive notifications.  
## **3.3. The Job Environment: Slurm Environment Variables**
When a job starts running, Slurm automatically sets up a series of environment variables within the job's execution environment. These variables provide dynamic information about the resource allocation and are very useful for writing flexible and reusable scripts.
The most useful environment variables include:
- `SLURM_JOB_ID`: The unique ID of the current job.  
- `SLURM_SUBMIT_DIR`: The directory where the `sbatch` command was executed.
- `SLURM_NTASKS`, `SLURM_CPUS_PER_TASK`: The numerical values corresponding to the requested resources, allowing the script to automatically adjust program parameters.  
- `SLURM_ARRAY_TASK_ID`: The index of the current task within a job array.  
- `SLURMD_NODENAME`: The hostname of the node on which the current task is running.  
## **3.4. Reference Tables: `#SBATCH` Directives and Environment Variables**

**Table: Important `#SBATCH` Directives**

| Directive         | Abbreviation | Function                                       | Example                      |
| ----------------- | ------------ | ---------------------------------------------- | ---------------------------- |
| `--job-name`      | `-J`         | Set a name for the job.                        | `--job-name=data_processing` |
| `--output`        | `-o`         | Specify the standard output file.              | `--output=job_%j.out`        |
| `--nodes`         | `-N`         | Request a specific number of nodes.            | `--nodes=4`                  |
| `--ntasks`        | `-n`         | Request a total number of tasks.               | `--ntasks=64`                |
| `--cpus-per-task` | `-c`         | Request the number of CPU cores per task.      | `--cpus-per-task=8`          |
| `--mem`           |              | Request memory per node (e.g., 16GB).          | `--mem=16G`                  |
| `--time`          | `-t`         | Set the run time limit.                        | `--time=2-00:00:00`          |
| `--partition`     | `-p`         | Submit the job to a specific partition.        | `--partition=compute`        |
| `--gpus`          |              | Request a specific number of GPUs for the job. | `--gpus=2`                   |
| `--array`         | `-a`         | Submit a job array.                            | `--array=1-100`              |
| `--dependency`    | `-d`         | Set a dependency on another job.               | `--dependency=afterok:12345` |

**Table: Essential Slurm Environment Variables**

| Variable              | Description                                                 | Common Use Case                                                        |
| --------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------- |
| `SLURM_JOB_ID`        | The unique ID for the current job.                          | Create a unique output directory: `mkdir /scratch/$USER/$SLURM_JOB_ID` |
| `SLURM_SUBMIT_DIR`    | The directory where `sbatch` was run.                       | Access input files: `cd $SLURM_SUBMIT_DIR`                             |
| `SLURM_NTASKS`        | The total number of tasks allocated to the job.             | Pass the number of tasks to an MPI application.                        |
| `SLURM_CPUS_PER_TASK` | The number of CPUs allocated per task.                      | Set `OMP_NUM_THREADS`: `export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK`   |
| `SLURM_ARRAY_TASK_ID` | The index of the current task in a job array.               | Select an input file: `input_file="data_${SLURM_ARRAY_TASK_ID}.csv"`   |
| `SLURMD_NODENAME`     | The hostname of the node where the current task is running. | Log which node performed a specific calculation.                       |

---
# Part IV: Harnessing Parallel Power 

## **4.1. The Fundamental Difference: Task and Core, Revisited**

As emphasized in Part I, understanding the difference between a **task** and a **core** is fundamental. A **task** is a process, while a **core** is the hardware resource that a task's threads can use. This distinction dictates the correct use of the `--ntasks` and `--cpus-per-task` directives. The  

`#SBATCH` directives are not just a list of resource requests; they are a formal contract about the parallel structure of the job. The scheduler uses this "contract" to place tasks and assign them to specific cores and nodes. An incorrect contract will lead to performance degradation or complete failure.
## **4.2. Serial Job (1 Task, 1 Core)**
This is the simplest case: a program that cannot use more than one core.
- **Key directives:** `--nodes=1`, `--ntasks=1`, `--cpus-per-task=1`.
- **Sample script:**
```Bash
    #!/bin/bash
    #SBATCH --job-name=serial_job
    #SBATCH --output=serial_job_%j.out
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1
    #SBATCH --mem=2G
    #SBATCH --time=01:00:00
    
    # Load necessary modules
    module load python/3.9
    
    # Run the serial program
    python my_serial_script.py
    ```

>[!NOTE] **Note:**
>- **Requesting more resources than necessary for a serial job is wasteful and can lower your scheduling priority in the future.  
## 4.3. Shared Memory Parallelism (OpenMP / Multithreaded)
For applications that use threads to parallelize work on a _single node_.
- **Key directives:** `--nodes=1`, `--ntasks=1` (or `--ntasks-per-node=1`), `--cpus-per-task=<number_of_threads>`.  
- **Sample script:**
  ```Bash
    #!/bin/bash
    #SBATCH --job-name=omp_job
    #SBATCH --output=omp_job_%j.out
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=16  # Request 16 cores for 1 task
    #SBATCH --mem=32G
    #SBATCH --time=04:00:00
    
    # Set the number of OpenMP threads to match the requested cores
    export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK
    
    # Load module and run the program
    module load gcc/11.2
    ```
- **Explanation:** This job requests a single task and grants that task 16 cores. The `OMP_NUM_THREADS` environment variable is then set to inform the OpenMP library that it can create 16 threads to utilize the allocated cores.  
## **4.4. Distributed Memory Parallelism (MPI)**
For applications designed to run across multiple nodes, communicating with each other through message passing.
- **Key directives:** `--nodes=<N>`, `--ntasks=<total_ranks>`, or `--ntasks-per-node=<ranks_per_node>`. Typically, `--cpus-per-task=1`.  
- **Sample script:**
```Bash
    #!/bin/bash
    #SBATCH --job-name=mpi_job
    #SBATCH --output=mpi_job_%j.out
    #SBATCH --nodes=4
    #SBATCH --ntasks-per-node=32  # 32 MPI ranks per node
    #SBATCH --cpus-per-task=1     # Each rank uses 1 core
    #SBATCH --time=08:00:00
    
    # Total tasks (ranks) will be 4 nodes * 32 tasks/node = 128
    
    # Load module and run the MPI program with srun
    module load openmpi/4.1
    srun./my_mpi_program
```
- **Explanation:** The `srun` command here plays a crucial role. It is not just a regular "run" command. `srun` reads the environment set up by Slurm (based on the `#SBATCH` directives), understands that 128 tasks need to be launched across 4 nodes, and then correctly starts the MPI processes on the respective nodes. It is the mechanism that executes the defined resource "contract."
## **4.5. Hybrid Parallelism (Hybrid MPI + OpenMP)**
The most complex model, combining both distributed memory between nodes and shared memory within each node.
- **Key directives:** A combination of the two models above. Example: `--nodes=2`, `--ntasks-per-node=4` (4 MPI ranks per node), `--cpus-per-task=8` (each MPI rank can use 8 OpenMP threads).  
- **Sample script:**
```Bash
    #!/bin/bash
    #SBATCH --job-name=hybrid_job
    #SBATCH --output=hybrid_job_%j.out
    #SBATCH --nodes=2
    #SBATCH --ntasks-per-node=4
    #SBATCH --cpus-per-task=8
    #SBATCH --time=12:00:00
    
    # Total resources: 2 nodes * 4 MPI ranks/node * 8 cores/rank = 64 cores
    
    # Set the number of OpenMP threads
    export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK
    
    # Load module and run the hybrid program
    module load intel-mpi/2021
    srun./my_hybrid_program
```
- **Explanation:** In this case, Slurm will allocate 2 nodes. On each node, it will launch 4 separate MPI processes. Each of those MPI processes will be given exclusive access to 8 cores. The `srun` command ensures this allocation, and the `OMP_NUM_THREADS` variable will instruct the OpenMP part of the program to use 8 threads on those cores.
## **4.6. Accelerated Computing (GPU)**
Requests nodes equipped with graphics processing units (GPUs).
- **Key directives:** `--gpus=<n>`, `--gpus-per-node=<n>`, or the more general syntax `--gres=gpu:<type>:<n>` (Generic RESource).  
- **Sample script:**
```Bash
    #!/bin/bash
    #SBATCH --job-name=gpu_job
    #SBATCH --output=gpu_job_%j.out
    #SBATCH --partition=gpu
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=4
    #SBATCH --mem=64G
    #SBATCH --gpus=1            # Request 1 GPU
    #SBATCH --time=02:00:00
    
    # Load CUDA module and run the program
    module load cuda/11.4
```

---
# **Part V: Scheduling and Workflow Automation**
In addition to running single jobs, Slurm provides powerful features for managing large-scale, complex, and automated workflows.
## **5.1. Simple Parallelization with Job Arrays**
- **Concept:** A job array is the most efficient way to submit and manage a large number of similar but independent jobs (e.g., processing 1000 different input files). Submitting a single job array creates much less overhead for the scheduler than submitting 1000 separate jobs.  
- **Syntax:** Use the `--array=<indices>` or `-a` directive. Indices can be specified in several ways:
    - Range: `--array=1-1000` (creates 1000 tasks with IDs from 1 to 1000).
    - Specific numbers: `--array=1,5,10,50` (creates 4 tasks with the listed IDs).
    - Step size: `--array=1-100:2` (creates tasks with IDs 1, 3, 5,..., 99).  
- **The `$SLURM_ARRAY_TASK_ID` Variable:** This is the key to making each task in the array unique. The script uses this variable to select a specific input file, create a separate output directory, or pass a different parameter to the application.  
- **Controlling Concurrent Runs:** The `%` operator allows you to limit the number of array tasks that can run simultaneously. For example, `--array=1-1000%50` will submit an array of 1000 tasks, but at any given time, a maximum of 50 tasks will be running. When one task completes, the next one in the queue will start. This is a crucial feature for avoiding overloading the queue or violating account limits.  
- **Sample Job Array Script:**
```Bash
    #!/bin/bash
    #SBATCH --job-name=array_job
    #SBATCH --output=logs/job_%A_%a.out  # %A is the array Job ID, %a is the Task ID
    #SBATCH --error=logs/job_%A_%a.err
    #SBATCH --array=1-100%10             # 100 tasks, run 10 at a time
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1
    #SBATCH --mem=4G
    #SBATCH --time=00:30:00
    
    # Create a list of input files
    INPUT_FILES=(/path/to/data/*.csv)
    
    # Select the input file based on the Task ID (bash arrays are 0-indexed)
    INDEX=$((SLURM_ARRAY_TASK_ID - 1))
    CURRENT_INPUT_FILE=${INPUT_FILES}
    
    echo "Running analysis on $CURRENT_INPUT_FILE"
```

```
./my_analysis_program --input $CURRENT_INPUT_FILE --output results/result_${SLURM_ARRAY_TASK_ID}.txt 
```
## **5.2. Creating Pipelines with Job Dependencies**
- **Concept:** Forces a job to wait until one (or more) other jobs have completed. This is essential for multi-step workflows, e.g., preprocessing -> simulation -> post-processing.  
- **Syntax:** Use the `--dependency=<type>:<jobID>` or `-d` directive.
- **Dependency Types:**
    - `afterok:<jobID>`: Start only after the job with ID `<jobID>` has completed successfully (exit code 0). This is the most common type.  
    - `afterany:<jobID>`: Start after job `<jobID>` has finished, regardless of success or failure.  
    - `singleton`: Start after any previously submitted job with the same name and user has finished. Useful for a final "cleanup" or "aggregation" step.  
- **Workflow Example:**
```Bash
    # Step 1: Submit the preprocessing job and get the Job ID
    $ JOB1_ID=$(sbatch --parsable step1_preprocess.sh)
    echo "Submitted preprocessing job with ID: $JOB1_ID"
    
    # Step 2: Submit the simulation job, dependent on the successful completion of Step 1
    $ JOB2_ID=$(sbatch --parsable --dependency=afterok:$JOB1_ID step2_simulation.sh)
    echo "Submitted simulation job with ID: $JOB2_ID"
    
    # Step 3: Submit the post-processing job, dependent on the successful completion of Step 2
    $ sbatch --dependency=afterok:$JOB2_ID step3_postprocess.sh
```
- The `--parsable` option of `sbatch` makes it print only the `jobID`, which is easy to assign to a variable.  
## **5.3. Targeting Specific Hardware with Constraints**
- **Concept:** On heterogeneous clusters, it may be necessary to request nodes with specific hardware features, such as a certain CPU family (AMD or Intel), a minimum amount of memory, or a specific type of network interconnect.  
- **Syntax:** Use the `--constraint=<feature>` or `-C` directive.  
- **Examples:**
    - `--constraint=intel`: Request nodes with Intel CPUs.
    - `--constraint="cascade|skylake"`: Request nodes with CPUs from the Cascade Lake or Skylake family.
    - `--constraint="gpu&v100"`: Request nodes that have a GPU, and that GPU must be a V100 type.
---
# **Part VI: Debugging and Performance Analysis**
## **6.1. Decoding Job Statuses and Reasons**
The Slurm scheduler is not just a queuing system but also a meticulous resource accountant. Every CPU hour and gigabyte of memory is tracked. A user's ability to run jobs now is mathematically tied to their past consumption. This creates a feedback loop where efficiency is rewarded. Understanding the status codes and reasons provided by Slurm is the first step to diagnosing problems.

- **Common Job States:**
    - `PD` (Pending): The job is waiting in the queue for resource allocation.
    - `R` (Running): The job is currently executing on nodes.
    - `CG` (Completing): The job has finished, and Slurm is in the process of cleaning up.
    - `CD` (Completed): The job has completed successfully (exit code 0).
    - `F` (Failed): The job terminated abnormally with a non-zero exit code.
    - `CA` (Cancelled): The job was cancelled by the user or an administrator.
    - `TO` (Timeout): The job was cancelled because it exceeded its set time limit.
    - `OOM` (Out of Memory): The job was cancelled because it used more memory than requested.  

- **Common Pending Reasons:** This is the most critical information for understanding why a job has not started.
    - `Priority`: One or more other jobs have a higher priority in the same partition.
    - `Resources`: There are currently not enough free resources (nodes, CPUs, memory) to satisfy the job's request.
    - `Dependency`: The job is waiting for another dependent job to complete.
    - `QOS...Limit`: The user or group has reached an allowed resource limit (e.g., `QOSMaxCpuPerUserLimit` - has used up the number of concurrently allowed CPUs).  
    - `JobHeldUser`: The job is being held by the user themselves (using `scontrol hold`).
## **6.2. Job Status Codes and Pending Reasons**
This table serves as a dictionary for decoding messages from Slurm, helping users self-diagnose issues in the queue.

**Part A: Job Status Codes**

|Code|Name|Explanation|
|---|---|---|
|`PD`|PENDING|The job is awaiting resource allocation.|
|`R`|RUNNING|The job is currently executing.|
|`CG`|COMPLETING|The job is in the process of completing and cleaning up.|
|`CD`|COMPLETED|The job has completed successfully.|
|`F`|FAILED|The job terminated with a non-zero exit code or other error.|
|`TO`|TIMEOUT|The job was cancelled for exceeding its time limit.|
|`OOM`|OUT_OF_MEMORY|The job was cancelled for using more memory than requested.|
|`CA`|CANCELLED|The job was cancelled by the user or an administrator.|
**Part B: Pending Reason Codes**

|Code|Explanation|User Action|
|---|---|---|
|`Priority`|There are other jobs with higher priority waiting.|Wait. Your priority will increase over time.|
|`Resources`|Not enough free resources to meet the job's request.|Wait, or reduce resource requests (fewer nodes/CPUs/memory) to potentially match available resources.|
|`Dependency`|The job is waiting for a dependent job to complete.|Check the status of the dependency job.|
|`QOS...Limit`|You have reached a limit (number of jobs, CPUs, memory) for your account.|Wait until your other jobs complete to free up resources.|
|`JobHeldUser`|The job is being held by you.|Use `scontrol release <jobID>` to allow the job to run.|
## **6.3. Diagnosing Failed Jobs**
When a job fails, a systematic diagnostic process is needed to find the cause.
1. **Check the Final Status with `sacct`:** This is the primary tool for post-run analysis. Use `sacct -j <jobID> --format=JobID,JobName,State,ExitCode,ReqMem,MaxRSS` to see important information.  
2. **Analyze `State` and `ExitCode`:**
    - If `State` is `FAILED`, look at the `ExitCode`. A code of `0:0` means success. Any other code indicates a problem. The exit code is often returned by the application itself, so consult the application's documentation.
    - If `State` is `OUT_OF_MEMORY`, compare `MaxRSS` (maximum memory used) with `ReqMem` (memory requested). If `MaxRSS` is close to or greater than `ReqMem`, you need to resubmit the job with a higher memory request.
3. **Check the Output Files:** Always check the job's `.out` and `.err` files. They often contain specific error messages from your application, providing the most important clues about the cause of failure.
4. **Use `scontrol show job`:** For jobs that have just completed (usually within 30 minutes), `scontrol show job <jobID>` provides a very detailed record of the job's parameters and environment, which can help detect misconfigurations.  
## **6.4. Interactive Debugging on Compute Nodes**
When the cause of failure is not obvious, the most effective method is to request an interactive session on a compute node to replicate the environment and debug directly.  
- **Command:** `srun --pty [resource_requests] bash`.  
- **Process:**
    1. Use `srun` to request an interactive session. It is crucial that the resource requests (`-p`, `-t`, `-c`, `--mem`, `--gpus`, etc.) match the failed job script to ensure the environment is replicated as accurately as possible.
    2. Once you get a command prompt on the compute node, manually perform the steps from your script: `module load...`, `export...`.
    3. Run your application directly on the command line. Observe any error messages that appear on the screen.
    4. Use debugging tools (like `gdb`) or add print statements to your source code to pinpoint the exact location of the error.
