* lazy connected components:
  Connected component analysis allows one to move from a binary objects' mask to individual objects. In ilastik, this is the crucial bridge between pixel and object classification. However, unlike the rest of ilastik image operators, this one is not 'lazy' and performs computations for the whole data set, wasting time and memory. If this feature is implemented, users will be able to interactively explore much larger datasets in the object classification workflow. 
**Additional skills**: C++ 
**Mentors**: Ulli, Thorben, Anna
* rectangular roi/multiscale views:
 The first part of the project would be concerned with giving the users a possibility to specify a region of interest other than the current field of view. With the tools provided by PyQt this shouldn't take too long. The second part is a fundamental change to the volumina viewer used in ilastik to enable it to compute image pyramids (mipmaps) and operate on them. 
**Mentors**: Thorben, Stuart<br>
 Remarks regarding pyramids:
  * We should not re-invent the wheel here: For example, ImageJ2 already defines an HDF5 document layout for pyramids, and we might be able to use this design in ilastik as well.
  * Since VIGRA already provides 2-dimensional pyramids, it may be natural to generalize them to higher dimensions instead of starting from scratch.
* 2d/3d object browser not only in carving:
  Although ilastik can segment and classify objects, there is no way to display them in 3D except in the carving workflow. We need a way to view selected objects, all objects or all objects with the same label, in the whole dataset or limited to a region of interest. A double click in the 3D display should center the slice views on this position.
**Mentors**: Thorben, Stuart, Carsten
* Proof-reading of the results:
  No automated segmentation algorithm is perfect. To compensate for this, ilastik has to be able to incorporate user corrections to its results. For classification, this would mean hard assignment of the pixels/objects to the corrected label and possibly adding them to the training set. 
**Mentors**: Stuart, Anna
* Better output:
  Currently, object classification of ilastik only returns labels assigned to objects. Many users are requesting more: volumetric measurements of objects, simple statistics, export of meshes. 
**Mentors**: Anna, Stuart, Chong for requirements? 

