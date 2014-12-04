This roadmap is supposed to give an overview on the current state of ilastik and things to expect in the near future. It also stores ideas for new developments, which are too large to fit in a single github issue.

**In code, but not yet (fully) documented**
* Possibility to switch classifiers in pixel classification (text based configuration possibility is not there yet)
* Export of outputs other than probability maps
* Headless object classification

**Currently under development**
* "Simple" Knime integration for the object classification workflow
* Lazyflow speedups, including start-up time optimization in batch processing
* Special workflow for the iiboost features and classifier for 3D neural EM data
* "Lazy" connected components and blockwise object features
* General Preprocessing: Cropping (already in a branch), and downsampling (as a separate workflow, which would transform an arbitrary data pile into an hdf5, best suited for ilastik)
* Decomposing inference for Automated Tracking

**What else we'd like to have**
* Read special hdf5 formats, e.g. from Fiji, Matlab
* Import 5D data from lists of pngs, e.g. as list of files named vol-T##-Z###-C##.png
* Error correction in carving: assign supervoxels to objects by clicking
* Reimplement carving back-end using vigra's graph-based algorithms. (Current Cython implementation is very slow.)
* Documentation as protocols, extending to other packages. E.g. how to segment cells in ilastik and then do analysis in FiJi.  
* Label import
* Variable importance for classification (as computed by random forest)
* Navigate to labels
* Simpler object feature selection dialog with feature groupings
* Workflow graph viewer / editor
* Overview of prediction results as a histogram of classes over time or over the stack
* Multiscale views. More details [here](https://github.com/ilastik/ilastik/wiki/GSoC-Project-Ideas).
* 2d/3d object browser and mesh export for workflows other than carving. More details [here](https://github.com/ilastik/ilastik/wiki/GSoC-Project-Ideas).
* OpenGL blending in volumina. More details [here](https://github.com/ilastik/ilastik/wiki/GSoC-Project-Ideas).
* Plugins for pixel classification features
* Rethink the headless interface: JSON input
* "Fancy" 3D visualization (e.g. the translucent volume rendering from NeuTu)
* "Dummy" workflow for individual applet testing
* GUI for switching classifiers, with custom parameter dialogues for each classifier
* QT5 and python3 - which dependencies support it already?
* Undo/redo for all user annotation
* Show the same view in all applets
* Start object classification from connected components
* Clusterized version of ilastik
