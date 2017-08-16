* Make an empty conda environment with python 3.6
* Add channel "ilastik-forge" to your condarc **before** conda-forge
* Install the package ilastik-deps-pc
* Make a directory called ilastik-meta and git clone ilastik, lazyflow and volumina into it
* Switch to qt5py3 branch in ilastik and volumina, py3 branch in lazyflow
* Add a file ilastik-meta.pth to $DEV_ROOT$/lib/python3.6/site-packages, with 
 `../../../ilastik-meta/lazyflow `
 `../../../ilastik-meta/volumina`
 `../../../ilastik-meta/ilastik`
* Add the future package: conda install future
* If necessary, conda install wsdt -c akreshuk
* python ilastik.py --debug should start now and Pixel Classification should work
* * If necessary, keep adding more packages

**Note:**
It can be that `vigra` and `tifffile` get installed from the `conda-forge` instead of `akreshuk` conda channel. Simply `conda remove vigra` and `conda install vigra -c akreshuk` to make sure you get the correct one.