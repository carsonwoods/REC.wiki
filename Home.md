Runtime Environment Capture (REC) is a lightweight wrapper designed to collect system information before running a script. 
The primary intended use of this project is to ensure the reproducibility of computation-based experiments. 
REC attempts to be as lightweight and unobtrusive as possible and introduces no overhead to existing jobs. 

## Installation Instructions
REC can be installed through pip:
```shell
pip install runtime-environment-capture
```

## Feature Overview
- Capture script stdout and stderr
- Collects job runtime and environment information (start time, stop time, environment variables, path, etc.)
- Supports launching jobs using the following mechanisms: CLI, Shell, Bash, Slurm, SGE
- Supports constructing Spack virtual environments before launching 
