Requires mkpy `v0.2.3` or higher.

This example shows two things

1. How to work around a corrupted log file and pull event codes from the `.crw`

2. How to calibrate a mkh5 HDF5 file with cal pulses from a different mkh5 file.

```
from pathlib import Path
import mkpy.mkh5 as mkh5

assert mkh5.__version__ == "0.2.3", "mkpy.mkh5 version must be 0.2.3"

# set for your own directories ..
MKDIG_DIR = Path("/home/turbach/TPU_Projects/mkpy_private/mkdig")
MKPY_DIR = Path("/home/turbach/testing/Sarcasm")

# Step 1. in your active working conda environment, update mkpy like so:
#
#   conda install mkpy=0.2.3 -c kutaslab
#

# Step 2. build an external cal file. This is the same as any other
# mkh5, the .crw just happens to be cal pulses
#
# Note: do *not* calibrate this file ... we want to keep these as raw AD values

cal_f = MKDIG_DIR / "sarc_cal525.crw"
cal_yhdr_f = MKDIG_DIR / "sarc_cal525.yhdr"

# these are used later for calibrating subject data 
cal525_h5 = MKPY_DIR / "sc525.h5"
calid = "sc525"

# external cal file, note the log_f is None and with_log_events="from_eeg"
sc525 = mkh5.mkh5(cal525_h5)
sc525.reset_all()
sc525.create_mkdata(
    calid,
    cal_f,
    None,   # look Ma, no log file
    cal_yhdr_f,
    with_log_events="from_eeg"  # new feature in 0.2.3, use crw event codes instead of log
)


# Step 2. convert subject EEG .crw/.log as usual, but calibrate with
# external h5 cal file

# dig files go in
crw_f = MKDIG_DIR / "sarc01.crw"
log_f = MKDIG_DIR / "sarc01.log"

crw2_f = MKDIG_DIR / "sarc01-2.crw"
log2_f = MKDIG_DIR / "sarc01-2.log"

yhdr_f = MKDIG_DIR / "sarc01.yhdr"

# mkpy file comes out 
sarc01_f = MKPY_DIR / "sarc01.h5"

# do it ...
sarc01 = mkh5.mkh5(sarc01_f)
sarc01.reset_all()
sarc01.create_mkdata("sarc01", crw_f, log_f, yhdr_f)  
sarc01.append_mkdata("sarc01", crw2_f, log2_f, yhdr_f)

# now calibrate with the external file, cals are negative but
# that's OK, we use absolute value, polarity doesn't matter.

# calibration params (these also work for plotting)
cal_specs = dict(
    n_points=5,  # pts to average
    cal_size=10,  # uV
    lo_cursor=-40,  # lo_cursor ms
    hi_cursor=40,  # hi_cursor ms
    cal_ccode=0,  # condition code
)

# calibration works as usual except we read cals from the external file
sarc01.calibrate_mkdata(
    "sarc01",  # which data to calibrate with these pulses
    **cal_specs,  # ** python sugar unpacks dict to key=value pairs
    use_file=cal525_h5,  # external h5 filename
    use_cals=calid,  # where to find the cal pulses in the external file
)

# You can (should) now view the external .h5 cal file and the
# calibrated sarc01.h5 file in pygarv

# You can (should) now view the external cal pulses as used for calibration
# ... very slow b.c. this cal file has 1000+ pulses
from matplotlib import pyplot as plt
print("Plotting cal pulses ... this is slow even with TurboVNC")

f, ax = sc525.plotcals(cal525_h5, calid, **cal_specs)
plt.show()
```
