# Running a CAM vs CAM comparison on Casper

Casper is NCAR's main data analysis and visualization machine, and thus a likely location where one would want to run diagnostics.  This package is always tested on Casper before any code modifications are accepted, and so should thus always work on Casper out of the box.  Additional information on the Casper system, including access and computer time accounting, can be found online [here](https://www2.cisl.ucar.edu/resources/computational-systems/casper).

## Steps to run diagnostics on Casper:

### 1.  Clone the diagnostics package, if you haven't already:

`git clone https://github.com/NCAR/CAM_diagnostics` 

### 2.  Load python 3.7 (other python versions should work, but are not currently tested):

`module load python/3.7.5`

### 3.  Load the NetCDF Operators:

`module load nco`

### 4.  Load the Main NCAR python libraries:

`ncar_pylib`
 
### 5.  Find and open the `config_cam_baseline.yaml` config file:

```
cd CAM_diagnostics
<open> config_cam_baseline.yaml
```

where `<open>` is a place-holder for whatever text editor you prefer (vim, emacs, nano, etc.).

### 7.  In the file, there are several variables that **must** be set.  They are (in order of appearance in the file):

In `diag_basic_info` config group:
* `cam_case_name:`           The name of the CAM run (case) that you are analyzing.
* `cam_climo_loc:`           Location where the CAM climatology (climo) files will be saved.
* `cam_baseline_case_name:`  The name of the CAM run (case) that you are comparing against.
* `cam_baseline_climo_loc:`  Location where the baseline CAM climatology (climo) files will be saved.
* `cam_regrid_loc:`          Location where regridded CAM climo files will be saved.
* `cam_diag_plot_loc:`       Location where the diagnostics plots and figures will be saved.

In `diag_cam_climo` config group:
* `cam_hist_loc:`  Location of the actual CAM history files you are analyzing.
* `start_year:`    First CAM year to include in diagnostics.
* `end_year:`      Last CAM year to include in diagnostics.
* `cam_ts_loc:`    Location where the CAM time-series files will be saved.

In `diag_cam_baseline_climo` config group:
* `cam_hist_loc:`  Location of the actual CAM baseline history files being compared against.
* `start_year:`    First CAM baseline year to include in diagnostics.
* `end_year:`      Last CAM baseline year to include in diagnostics.
* `cam_ts_loc:`    Location where the CAM baseline time-series files will be saved.

Although that looks like a lot of different variables, it should be noted that many of them will likely only need to be set once (e.g. directories where diagnostic output files are stored), and so subsequent CAM diagnostic runs will likely require less modifications.

### 8.  Run the diagnostics package:

`./run_diag --config-file config_cam_baseline.yaml`


