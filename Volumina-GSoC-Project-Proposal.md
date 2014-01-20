Volumina is a slicing viewer for large volumetric datasets, written in Python. Huge volumetric datasets (terrabytes of data) are becoming increasingly common in many sciences. Volumina allows to display and navigate through slicing views of this data, which resides on the hard disk but is too large for main memory. The current implementation can stream tiles from hdf5 files using h5py, processes the slices using numpy transformations, and displays them as grayscale or color-mapped data layers in a PyQt widget.

The idea of this project is to improve the display performance by reimplementing the tiled image display component in PyOpenGL. We intend to make the faster Volumina available via PyPI.

**TODO:** 
* create a dummy project that displays a public small volume in volumina, without vigra dependencies
* implement different image transformations as OpenGL Shader
* asynchronous tiled viewport updates
* blending of layers
* level of detail - zooming support (optional)
* arbitrary slicing: we usually look at slices of the volume along the x,y and z axes - but we want to be able to rotate the camera and see slices in arbitrary directions, which needs specialized data loading