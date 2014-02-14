# volumina projects

## Use OpenGL for blending layers in volumina

[volumina](https://github.com/ilastik/volumina) is a slicing viewer for large 3D/4D datasets, written in Python. Huge volumetric datasets (sometimes terabytes of data) are becoming increasingly common in many sciences. volumina allows to display and navigate through slicing views of this data, which resides on the hard disk but is too large for main memory. The current implementation can stream tiles from hdf5 files using h5py, processes the slices using numpy transformations, and displays them as grayscale or color-mapped data layers in a PyQt widget.

At the moment volumina uses a background layer [QGraphicsView](http://qt-project.org/doc/qt-4.8/qgraphicsview.html) to draw images to the screen after manually blending together data from different sources. Instead of doing some post-processing and the blending in Python using numpy, we would prefer to make use of the graphics card. 
The content of each layer in each tile is computed on demand asynchronously by the computational backend [lazyflow](https://github.com/Ilastik/lazyflow). In volumina each tile keeps track of progress and indicates whether the currently displayed content is up to date. This needs to be taken care of when reimplementing the display component.

![volumina Screenshot](https://dl.dropboxusercontent.com/u/10982177/volumina.png)

The idea of this project is to improve the display performance by reimplementing the tiled image display component in PyOpenGL. We intend to make the faster volumina available via PyPI.

**Additional Project Ideas**
* level of detail - zooming support (optional)
* arbitrary slicing: we usually look at slices of the volume along the x,y and z axes - but we want to be able to rotate the camera and see slices in arbitrary directions, which needs specialized data loading

**Required Skills:** Python, OpenGL, a bit of PyQt

**Mentors:** Thorben Kröger, Carsten Haubold

**Contact:** [ilastik-devel@ilastik.org](mailto:ilastik-devel@ilastik.org)


## Multiscale views based on pyramids
Currently, when a user navigates through a 3D volume, our [volumina](https://github.com/ilastik/volumina) viewer always displays images in full resolution. This is sometimes not necessary, e.g. when moving through the volume along an axis where each slice is only displayed for a short time, or when zooming out. Our processing steps are designed to work on full resolution data at the moment, but the display pipeline can be overhauled to allow for multiscale image pyramids (2D/3D). volumina should automatically compute the image pyramids, cache them, and use them for displaying. The viewer can then improve the displayed quality progressively if needed, by choosing higher quality pyramid levels (e.g. if the user stopped moving through the volume, or is zooming in).

  * For example, [ImageJ2](http://developer.imagej.net/) already defines an HDF5 document layout for pyramids, and we might be able to use this design in ilastik as well.
  * Since [VIGRA](http://ukoethe.github.io/vigra/) already provides 2-dimensional pyramids, it may be natural to generalize them to higher dimensions instead of starting from scratch.

**Required skills**: Python

**Mentors**: Thorben Kröger, Stuart Berg

**Contact:** [ilastik-devel@ilastik.org](mailto:ilastik-devel@ilastik.org)

## 2d/3d object browser not only in carving:
Although [ilastik](http://ilastik.github.io/index10.html) can segment and classify 3D objects, there is no way to display them in 3D except in the carving workflow. We need a way to view selected objects, all objects or all objects with the same label, in the whole dataset or limited to a region of interest. To display the 3D carving results, our viewer [volumina](https://github.com/Ilastik/volumina) simply uses [VTK](http://www.vtk.org)'s Python bindings. One could either extend this functionality to make it accessible in all views, or replace it with a better alternative.

An important component of this task is the decision of which data to select and how to display it. Object classification results in binary masks for large 3D volumes. One could extract single objects from this mask and generate meshes (e.g. using Marching Cubes), or use a ray casting approach to display the iso-surface. The user should be able to navigate the 3D view in sync with the slice views as seen in the screenshot above. A double click in the 3D display should center the slice views on this position.

**Additional ideas:** It would be nice to be able to overlay the rendered 3D object in the 2D slice views to give the user an impression of the 3D structure of the contour he sees in the slices.

**Required skills**: Python, some 3D rendering / ray casting experience

**Mentors**: Thorben Kröger, Stuart Berg, Carsten Haubold

**Contact:** [ilastik-devel@ilastik.org](mailto:ilastik-devel@ilastik.org)

# ilastik projects

## User Experience Improvements in ilastik

[ilastik](http://ilastik.github.io/index10.html) aims to enable non-experts to
apply machine learning algorithms to their image processing problems. While
user experience is a big part of this goal, the development team mainly
consists of researchers who cannot dedicate a lot of time to designing
intuitive user interfaces or supporting a wide range of input / output
formats. This project provides a good opportunity to become familiar with
several image processing / machine learning algorithms while working on the
current user interface of ilastik.

The following would make valuable improvements to the user experience of ilastik:

* Currently, object classification of ilastik only returns labels assigned to objects. Many users are requesting more: volumetric measurements of objects, simple statistics, export of meshes. (e.g. [fiji](http://imagej.nih.gov/ij/docs/guide/146-30.html) has a nice set of statistics)
* Navigate to frames with labels
* Import labels from other tools
* Workflow graph viewer / editor
* Export and allow batch processing for intermediate results
* Variable importance for classification features
* Overview of prediction results as a histogram of classes over time or over the stack
* Feature groupings for easier navigation and selection

**Required Skills:** Python, familiarity with PyQt

**Mentors:** Anna Kreshuk, Stuart Berg, Burcin Erocal

**Contact:** [ilastik-devel@ilastik.org](mailto:ilastik-devel@ilastik.org)

## lazy connected components:
Connected component analysis allows one to generate a label image from binary image of object masks. In [ilastik](http://ilastik.org/sfn), this is the crucial bridge between pixel and object classification. However, unlike the rest of ilastik image operators, this one is not 'lazy' and performs computations for the whole data set, wasting time and memory. We have developed blockwise connected component analysis operators, but they are not applied in ilastik yet. The task for this project is to develop a lazy connected component building block for our processing pipeline. This incorporates caching neighbouring blocks, because the objects (often neurones) we look at here can extend over a large number of blocks. When caching the blocks, one also needs to ensure consistent object id's, which are a result of the connected component analysis, but could be different for each block. 

If this feature is implemented, users will be able to interactively explore much larger datasets in the object classification workflow. (In the case that the performance turns out to be a show stopper, we recommend using C++ for the critical components and wrapping them in Python.)

**Required skills**: Python, optionally C++ 

**Mentors**: Ullrich Köthe, Thorben Kröger, Anna Kreshuk

**Contact:** [ilastik-devel@ilastik.org](mailto:ilastik-devel@ilastik.org)