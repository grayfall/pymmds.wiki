Some utility functions to make your life easier

    mmds.read_dm(path:str, sep:str='\t') -> pandas.core.frame.DataFrame
        Read a distance matrix. The first row and column are used as column and row
        indices respectively. The function can parse both active and supplementary
        DMs and the results are readily compatible with `Space.__init__` and 
        `Space.project`.
        :param path: a path to a (possible gzipped) table; compressing is inferred
        from file extension.
        :param sep: table separator symbol
        :return: a pandas data frame (dm); dm.keys() and dm.index contain sample
        names