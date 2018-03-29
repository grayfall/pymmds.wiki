Welcome to the pymmds wiki!

DESCRIPTION
    Classic metric MDS transforms a symmetric matrix of metric distances between N
    objects into a set of projections in an orthonormal space. The method is akin to
    PCA, though unlike PCA it doesn't provide a straightforward way to project new
    objects onto the space. This package implements an active metric MDS method
    described in "Principal Component and Correspondence Analysis in R" by
    Dr. Herve Abdi (2017) and is thus similar to package bios2mds written in the R
    language. The method allows new objects to be projected onto an existing space
    defined by a set of active objects.

CLASSES
   
    class Space
     |  Methods defined here:
     |  
     |  __init__(self, dm:pandas.core.frame.DataFrame)
     |      Initialise the Space and calculate active samples' positions.
     |      The DM must be strictly finite, real and symmetric. It's index must be
     |      equal to its keys.
     |      :param dm: a metric distance matrix
     |  
     |  project(self, dm:pandas.core.frame.DataFrame) -> pandas.core.frame.DataFrame
     |      Project supplementary samples onto the Space. The DM must be strictly
     |      finite and real. There should be a column for each active sample.
     |      :param dm: a metric distance matrix
     |      :return: a pandas data frame with coordinates of supplementary samples,
     |      one sample per row; each column encodes a dimension in the Space;
     |      columns are sorted with respect to the fraction of variance explained
     |      by the corresponding dimensions in descending order.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  active
     |      Active samples's coordinates.
     |      :return: a pandas data frame with coordinates of active samples,
     |      one sample per row; each column encodes a dimension in the Space;
     |      columns are sorted with respect to the fraction of variance explained
     |      by the corresponding dimensions in descending order
     |  
     |  explained
     |      The fraction of variance explained by each dimension.
     |      :return: an array of floating point numbers
     |  
     |  keys
     |      Active samples
     |      :return: a list of names
     |  
     |  ndim
     |      The number of dimensions. There can be at most `len(keys)` dimensions,
     |      though it is not uncommon to get fewer dimensions. For example, due to
     |      numerical instability or poor metric estimations some dimensions might
     |      end up with near-zero negative eigenvalues and are consequently dropped.
     |      :return: an integer

FUNCTIONS
    read_dm(path:str, sep:str='\t') -> pandas.core.frame.DataFrame
        Read a distance matrix. The first row and column are used as column and row
        indices respectively. The function can parse both active and supplementary
        DMs.
        :param path: a path to a (possible gzipped) table; compressing is inferred
        from file extension.
        :param sep: table separator symbol
        :return: a pandas data frame (dm); dm.keys() and dm.index contain sample
        names