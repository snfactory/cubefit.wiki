The main entry point is the Yorick script `run_ddt.i`

It takes as an argument the filename of another Yorick script. This script contains all the inputs and output filenames and optional parameters. `run_ddt.i` does the following:

* includes `ddt_startup.i`. This includes all the necessary modules (Yorick and DDT-specific), like a lot of `import`s in Python.

* For job=0, it includes `run_ddt_galaxy_subtraction_all_regul_variable_all_epoch.i`. For other job numbers, it includes different scripts.

The following details the script `run_ddt_galaxy_subtraction_all_regul_variable_all_epoch.i`

### Set-up

`ddt = ddt_setup_ddt(option_include_file)`  [defined in `ddt_setup.i`]

does a few scalar parameter checks

**cube I/O**

`ddt_data = ddt_read_dataset(in_cube, ... )` [defined in `ddt_io.i`]

`in_cube` is a list of cube filenames

Calls `ddt_read_datacube()` repeatedly. Each call:

* calls `ddt_get_axis()` - kinda gets WCS for single axis
* calls `ddt_read_array()` - simple read with BSCALE/BZERO FITS handling
* returns hash table with members `x, y, lambda, data, weight`. `x, y` apparently not used.

**Header keys**

Reads select keywords from a single FITS header. Uses the final ref if there is one, otherwise, just uses
the first FITS file in the `in_cube` list.

**PSF creation**

Does different things depending on `PARAM_PSF_TYPE` variable. For `"ES-PSF"`:

* calls `ddt_psf_from_GS(PARAM_PSF_ES, ...)` (input is 2-d array from option file) [defined in `ddt_psf_toolbox.i`]
  * calls `ddt_ES_param_from_GS()` to calculate `ellipticity` and `alpha`.
  * calls `ddt_gaussian_moffat_psf()` with inputs `ellipticity` and `alpha`.
    * calls `gaussian_moffat_psf_2d()`
      * calls `gaussian_moffat_psf()`

In the above functions, `ellipticity` and `alpha` are both 2-d arrays where the first axis corresponds to wavelength and the second axis corresponds to time.

For `"G-PSF"` it loads the PSF from FITS files... which is strange because in the example input files, there
YAML filenames where the FITS files should be.

**Loading the model**

* calls `ddt_setup_model()` with different parameters depending on whether `galaxy_file` is defined in the
  input setup script. Basically, this just initializes some empty arrays of the right size.

**ADR**

calls `ddt_calculate_adr()` [defined in `ddt_adr.i`]