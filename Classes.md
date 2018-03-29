There is only one class lightweight class implementing all the MDS logic

    class Space(builtins.object)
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
