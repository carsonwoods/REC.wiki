REC is designed to be easy to use. A basic REC launch command looks like this:
```shell
rec echo "Hello World"
```
By default, no output will be produced in stdout. By default, a logfile will be created using the following format: `rec-%H-%M-%S.out`. 
This will include all of the collected heuristics for the run, as well as the stdout and stderr for the command issued. 

Additional flags (and how to use them) can be found using
```shell
rec -h
```


## Anatomy of a REC Log
A lot of information is collected by default. Lets take a look at the output log for the above example.
```json
{
    "name": "rec-19-19-56",
    "hostname": "carson-workstation",
    "architecture": "arm64",
    "environment": {
        "PWD": "/Users/carsonwoods/dev/rec",
    },
    "runtime_mode": {
        "name": "shell_command",
        "version": ""
    },
    "executables": {
        "pylint": {
            "version": "pylint 2.12.2"
        }
    },
    "hash": "a8cf46fcee94395c6590d18c3a4870fe5cdfb15857d03f4269c7b16ea7a992fe",
    "start_time": "19:26:21",
    "end_time": "19:26:21",
    "stdout": "\n--------------------------------------------------------------------\nYour code has been rated at 10.00/10 (previous run: 10.00/10, +0.00)\n\n",
    "stderr": ""
}
```
In a CLI based run, the executable section contains information about the single command being run. 
In a script based launch, executables are all the executables that could be found by REC in a script file. 
You will have a much larger environment section on your run, but that has been redacted as I'm running this on my personal machine. 
To collect verbose information about a version of an executable being run, use the `--verbose-version` flag. 