# Slurm HPC Guide

**Comprehensive guide to Slurm HPC, including batch scripting, parallelism strategies, job arrays, and workflow automation for researchers and HPC practitioners.**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)  
[![GitHub Repo Size](https://img.shields.io/github/repo-size/hongthai-lenguyen/slurm_hpc_guide)](https://github.com/hongthai-lenguyen/slurm_hpc_guide)

---

## **Table of Contents**

1. [Introduction](#introduction)  
2. [Part I: Core Concepts](#part-i-core-concepts)  
3. [Part II: Command Line](#part-ii-command-line)  
4. [Part III: Writing Batch Scripts](#part-iii-writing-batch-scripts)  
5. [Part IV: Harnessing Parallel Power](#part-iv-harnessing-parallel-power)  
6. [Part V: Scheduling & Workflow Automation](#part-v-scheduling--workflow-automation)  
7. [Part VI: Debugging & Performance Analysis](#part-vi-debugging--performance-analysis)  
8. [Usage](#usage)   

---

## **Introduction**

This repository provides a detailed guide for using **Slurm**, the leading workload manager in **High-Performance Computing (HPC)** environments. It covers fundamental concepts, command-line usage, batch script writing, parallel execution strategies (OpenMP, MPI, hybrid), job arrays, workflow automation, and debugging techniques.

This guide is aimed at:

- Researchers running computational experiments on HPC clusters  
- Students learning Slurm for academic purposes  
- HPC practitioners optimizing resource utilization  

---

## **Part I: Core Concepts**

- HPC cluster architecture: **Login nodes vs. Compute nodes**  
- Slurm scheduler overview: resource allocation, execution framework, queue management  
- Key concepts: node, partition, job, job step, task vs. core  

> For full content, see [slurm_guide.md](slurm_guide.md)

---

## **Part II: Command Line**

- Submitting jobs: `sbatch`, `srun`, `salloc`  
- Monitoring jobs and queues: `squeue`, `sinfo`  
- Managing jobs: `scancel`, `scontrol`  
- Reviewing job history: `sacct`  

---

## **Part III: Writing Batch Scripts**

- Structure of Slurm batch scripts (`#!/bin/bash`, `#SBATCH` directives)  
- Resource requests: nodes, CPUs, memory, time, GPUs  
- Environment variables: `SLURM_JOB_ID`, `SLURM_SUBMIT_DIR`, `SLURM_ARRAY_TASK_ID`  

---

## **Part IV: Harnessing Parallel Power**

- **Serial Jobs:** Single task, single core  
- **Shared Memory Parallelism:** OpenMP / multithreaded applications  
- **Distributed Memory Parallelism:** MPI across multiple nodes  
- **Hybrid Parallelism:** MPI + OpenMP  
- **GPU Computing:** Accelerated resource requests with `--gpus` or `--gres`  

---

## **Part V: Scheduling & Workflow Automation**

- Job arrays: efficient management of large numbers of similar jobs  
- Job dependencies: sequential multi-step workflows  
- Hardware constraints: targeting specific CPUs, GPUs, or nodes  

---

## **Part VI: Debugging & Performance Analysis**

- Interpreting job states and pending reasons (`PD`, `R`, `CD`, `OOM`)  
- Diagnosing failed jobs using `sacct`, `.out/.err` files, and `scontrol show job`  
- Interactive debugging on compute nodes with `srun --pty`  

---

## **Usage**

Clone the repository:
```bash
git clone https://github.com/hongthai-lenguyen/slurm_hpc_guide.git
cd slurm_hpc_guide
```
