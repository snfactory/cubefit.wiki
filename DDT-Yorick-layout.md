The main entry point is the Yorick script `run_ddt.i`

It takes as an argument the filename of another Yorick script. This script contains all the inputs and output filenames and optional parameters. `run_ddt.i` does the following:

* includes `ddt_startup.i`. This includes all the necessary modules (Yorick and DDT-specific), like a lot of `import`s in Python.

* For job=0, it includes `run_ddt_galaxy_subtraction_all_regul_variable_all_epoch.i`. For other job numbers, it includes different scripts.

The following details the script `run_ddt_galaxy_subtraction_all_regul_variable_all_epoch.i`

### Set-up

`ddt = ddt_setup_ddt(option_include_file)`  (defined in `ddt_setup.i`)

* does a few scalar parameter checks

* calls `ddt_data = ddt_read_dataset(in_cube, ... )` (defined in `ddt_io.i`)

  `in_cube` is a list of cube filenames

  * calls `ddt_read_datacube()` repeatedly
    * returns hash table with members x, y, lambda, data, weight (x, y apparently not used)
    * calls `ddt_get_axis()` - kinda gets WCS for single axis
    * calls `ddt_read_array()` - simple read with BSCALE/BZERO FITS handling
