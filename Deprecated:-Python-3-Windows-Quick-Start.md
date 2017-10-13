## Prerequisites

You need to have either [Miniconda or Anaconda](https://conda.io/docs/user-guide/install/index.html) with Python 3 installed. You'll also need git, which can be installed via `conda install git`.

## How to create a ilastik environment with conda

1. Download or checkout the file _ilastik_env_package_list_export.txt_ from the repository https://github.com/dstronczek/ilastik_py3win_quick_start
2. Use the following command (you can change the name of the environment if you want):
    `conda create --name ilastik_env --file ilastik_env_package_list_export.txt --override-channels -c defaults -c conda-forge -c DavidStronczek`
3. Confirm the installation. This make take a while.
4. Download or checkout the branch qt5py3 of the ilastik-meta repo into the conda environment:
    `cd path\to\conda\envs\ilastik_env\`  
    `git clone https://github.com/ilastik/ilastik-meta`  
    `cd ilastik-meta`  
    `git checkout qt5py3`  
    `git submodule update --init --recursive`
5. TEMPORARY FIX: Fix a bug in the file _ilastik-meta/ilastik/ilastik/workflows/\_\_init\_\_.py_. Change line 67
    `from .tracking.structured.structuredTrackingWorkflow import StructuredTrackingWorkflowFromBinary`  
to include the second import  
    `from .tracking.structured.structuredTrackingWorkflow import StructuredTrackingWorkflowFromBinary, StructuredTrackingWorkflowFromPrediction`  
This should be fixed in future ilastik versions.
6. Compile the python code with the python in your ilastik environment. In _ilastik-meta_ execute the following command:  
    `activate ilastik_env`  
    `python -m compileall lazyflow volumina ilastik`
7. Download or checkout the file _ilastik-meta.pth_ from the repository https://github.com/dstronczek/ilastik_py3win_quick_start and copy it into your conda environment into the folder _\Lib\site-packages\_
8. Download or checkout the file _default_ilastikrc_ from the repository https://github.com/dstronczek/ilastik_py3win_quick_start and copy it into your home folder (c:\users\YourName\) as _.ilasticrc_
9. In the folder path\to\conda\envs\ilastik_env\ilastik-meta\ilastik execute the following to start ilastik  
    `python ilastik.py`
