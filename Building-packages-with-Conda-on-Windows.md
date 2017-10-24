# Building packages with Conda on Windows

This is a guide on how to create binaries for conda packages on Windows.

## 1. Install conda

Before starting you'll need conda. You can either install [Miniconda](https://conda.io/miniconda.html) or [Anaconda](https://www.anaconda.com/download/).
Miniconda contains the basic packages necessary for getting started and will download everything else if required.
Anaconda also contains a large collection of pre-downloaded packages and hence requires more disk space.
Ultimately, it makes no difference, as both distributions will download any package that is not already cached locally.

The installation should be straight forward, but additional infos can be found [here](https://conda.io/docs/user-guide/install/windows.html).
Due to restrictions on file name length in .NET, it is preferable to install conda into a top-level direction, e.g. c:\conda.
Since conda sometime creates very nested directory structures, and creates temporary subfolders for each build containing unique 13 digit extensions, the file paths can get very long and exceed 250 characters. That causes some tools to fail because older, underlying libraries cannot handle these file name sizes.
Currently, there is no other workaround for long file names known.

## 2. Install conda-build

Once you have installed conda, you can install conda-build, a package which handles the build process of conda recipes. You can use the command `conda install conda-build` to install the packages.
You can also use `conda update --all` to update your current installation of conda and conda-build and ensure you always have the latest version.

## 3. Install Microsoft Visual Studio

Download and install the respective version of [Microsoft Visual Studio](https://www.visualstudio.com/vs/older-downloads/).
You might need to sign up for a free Microsoft account in order to access the download.
The Visual Studio is needed for compiling code as well as [troubleshooting bugs or errors in code and recipe](https://github.com/ilastik/ilastik/wiki/Troubleshooting-Common-Errors-while-building-with-Conda-on-Windows).
At the time of writing, we use the version VC14, which corresponds to Visual Studio 2015.
Again, the installation should be straight forward.

## 4. Download the recipe, you want to build

Using either git (`conda install git` if not already installed on your system) or similar download the recipe you want to build. If you want to create your own recipe or modify an existing one, see the entry [here](https://github.com/ilastik/ilastik/wiki/Creating-Conda-recipes-on-Windows).

The recipe is usually a folder containing the following files:

* meta.yaml -- A config file which describes and configures the recipe's metadata to conda and will be used by conda-build to create the environments and package names, among other things.
* bld.bat -- The actual command file which contains instructions on how to create the package, e.g. calling Python to compile the code, or CMake to create Visual Studio project files and execute these projects.
* build.sh -- Another command file for execution on Linux and Max. Can be ignored or missing if only developing on Windows.
* (optionally) patch files -- These files contain git-patches for the source code of the recipe. The patches are applied by conda-build before the bld.bat is executed, if they are listed in the meta.yaml.
* (optionally) test files -- These files will be used for testing the built packages. Tests need to be added to the meta.yaml file.

## 5. Building the package

Navigate to the folder containing the recipe and run the command `conda build .`

Sometimes you want or need to specify (additional) channels for downloading the required packages.
In this case add `-c name_of_the_channel` to the command above.
You can also add multiple channels, they will be searched in the order that you specify them, then the channels which are already used by the local configuration of conda.
If you don't want conda to use the default channels, you can add `--override-channels`.
In that case only the channels you added via `-c` will be used and in the order you specified.
If required packages cannot be found in the available channels, the build process will stop with an error message.

Usually, it is helpful to capture the output of the build process, especially to debug errors.
You can add `> logfile.txt 2>&1` at the end of your command to redirect all output into *logfile.txt*.

Conda-build takes the following steps when building a package:

1. A new, temporary folder is created in c:\conda\conda-bld (depending, of course, on where you installed conda). It is named after the package you're trying to build as well as a 13 digit number to avoid duplicate folders when a second build process is started.
2. Inside this folder, a temporary environment *_h_env* is created. Into this environment all the packages required for building are installed, as specified in the *meta.yaml* file.
3. The code is downloaded into the subfolder *work*, usually from a git repository, again, as specified in *meta.yaml*. The build files *bld.bat* and *build.sh* are also copied into the folder.
4. (optionally) If one or multiple patch files are specified in the recipe, they will now be applied to the code, more on patches can be found [here](https://github.com/ilastik/ilastik/wiki/Creating-patches-for-Conda-recipes).
5. The temporary build environment is activated and several environmental variables are set (e.g. *LIBRARY_PREFIX*, *CONDA_PY*, etc.).
6. The *bld.bat* (or *build.sh* on Linux/Mac) is executed inside *work*.
7. (optionally) Another environment is created, called *_t_env*, in which the tests are performed.
8. If no errors occured during the build or test process, an archive is generated containing the final binaries and the recipe and it is placed into c:\conda\conda-bld\win-64 (or a different folder depending on your OS and installation path).
9. Unless there have been errors, the temporary folder in c:\conda\conda-bld is deleted.
10. (optionally) If the *anaconda_upload* property is set to yes, the created archive will automatically uploaded to your Anaconda channel.

For some reason conda-build sometimes inserts a whole new building process between steps 7 and 8, using the conda-recipe from the downloaded source code. If that build fails, the original build is also terminated. Disabling testing can sometimes prevent that from happening, but not always.
If the problem persists, changes made to the original recipe in order for it to build correctly, must also be applied to the original recipe file using a [patch](https://github.com/ilastik/ilastik/wiki/Creating-patches-for-Conda-recipes).
There is no other workaround known at the time of writing.

## 6. Result

If the build was successful, conda-build will exit with no error (return value 0) and will offer a command to upload the binaries to your Anaconda channel, unless the property *anaconda_upload* is set to yes, in which case it will happen automatically.

Errors in the build or during testing will terminate the process with return value 1. You can also specifiy conditions in the *bld.bat* or in test files to provoke these interruptions. This can be useful for [troubleshooting bugs](https://github.com/ilastik/ilastik/wiki/Troubleshooting-Common-Errors-while-building-with-Conda-on-Windows).

The temporary work directory is only deleted, if no error was thrown, i.e., if there were errors, you can look at the project files and the code that was generated directly, without having to manually generate them in a similar setup.