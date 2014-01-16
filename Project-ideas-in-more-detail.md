* lazy connected components:
  Connected component analysis allows one to move from a binary objects' mask to individual objects. In ilastik, this is the crucial bridge between pixel and object classification. However, unlike the rest of ilastik image operators, this one is not 'lazy' and performs computations for the whole data set, wasting time and memory. If this feature is implemented, users will be able to interactively explore much larger datasets in the object classification workflow. 
**Additional skills**: C++ 
**Mentors**: Ulli, Thorben, Anna
* rectagular roi/multiscale views:
 The first part of the project would be concerned with giving the users a possibility to specify a region of interest other than the current field of view. With the tools provided by PyQt this shouldn't take too long. The second part is a fundamental change to the volumina viewer used in ilastik to enable it to compute image pyramids (mipmaps) and operate on them. 
**Mentors**: Thorben, Stuart

