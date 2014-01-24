[Volumina](https://github.com/Ilastik/volumina) is a slicing viewer for large 3D/4D datasets, written in Python. Huge volumetric datasets (terrabytes of data) are becoming increasingly common in many sciences. Volumina allows to display and navigate through slicing views of this data, which resides on the hard disk but is too large for main memory. The current implementation can stream tiles from hdf5 files using h5py, processes the slices using numpy transformations, and displays them as grayscale or color-mapped data layers in a PyQt widget.

At the moment Volumina uses a background layer [QGraphicsView](http://qt-project.org/doc/qt-4.8/qgraphicsview.html) to draw images to the screen after manually blending together data from different sources. Instead of doing some post-processing and the blending in Python using numpy, we would prefer to make use of the graphics card. 
The content of each layer in each tile is computed on demand asynchronously by the computational backend [lazyflow](https://github.com/Ilastik/lazyflow). In Volumina each tile keeps track of progress and indicates whether the currently displayed content is up to date. This needs to be taken care of when reimplementing the display component.

![Volumina Screenshot](https://dl.dropboxusercontent.com/u/10982177/volumina.png)

The idea of this project is to improve the display performance by reimplementing the tiled image display component in PyOpenGL. We intend to make the faster Volumina available via PyPI.

**Additional Project Ideas**
* level of detail - zooming support (optional)
* arbitrary slicing: we usually look at slices of the volume along the x,y and z axes - but we want to be able to rotate the camera and see slices in arbitrary directions, which needs specialized data loading

**Required Skills**
* Python
* OpenGL
* a bit of PyQt

**Contact**

[ilastik-devel@ilastik.org](mailto:ilastik-devel@ilastik.org)