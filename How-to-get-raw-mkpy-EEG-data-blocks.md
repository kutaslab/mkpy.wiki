```
from mkpy import mkh5

# work with the raw EEG if necessary
eeg_f = '../data/sub000p3.h5'
eegh5 = mkh5.mkh5(eeg_f)  # connect mkpy to the HDF5

# dblock_paths
#    an iterable list of HDF5 paths to all the data blocks in the mkh5 file
#    Ex. ["sub000/dblock_0", "sub000/dblock_1"]

dbpaths = eegh5.dblock_paths
for dbpath in dbpaths:
    # dblock is numpy array with raw data for
    # this data block ... clock ticks, events, EEG
    hdr, dblock = eegh5.get_dblock(dbpath)

 
```

 
