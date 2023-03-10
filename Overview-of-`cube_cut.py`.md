# Introduction

This wiki page will walk you through the functionality of `cube_cut.py`'s classes

# CutoutFactory 

The `CutoutFactory` class takes in a TESS observation cube (of product type SPOC or TICA) and outputs a cutout file formatted similarly to a TESS target pixel file. The cutout file contains cutouts of the FFIs from the cube stack. The main method of `CutoutFactory` is `cube_cut`. 

## `__init__`

This method declares an attribute called `img_kwds` which contains image header keywords that will be available in the cutout target pixel file, as well as other attributes which will be called later in the class.  

## `_parse_table_info`

For the WCS alignment, the FFI in the middle of the FFI stack is selected to be the reference image from which the WCS information is taken. In this method, the middle FFI is selected, and its WCS information is extracted and assigned to the attribute `cube_wcs`. The image header keywords from this FFI are also taken and stored in the `img_kwds` attribute.

## `_get_cutout_limits`

This method begins by taking the input coordinates of a target and converting it to pixel coordinates using the WCS information extracted from the middle FFI in `_parse_table_info`. Then, for each axis (rows and columns), it gets the limit by taking the center pixel coordinates of a target, subtracting by `1` ([VERIFY:] because the center pixel coordinates are returned in 1-up), then adding and subtracting by 1/2 the cutout size requested for that axis (`dim`) to get the upper and lower limits, respectively.

TODO: Maybe add an example here? 

## `_get_full_cutout_wcs`

This method takes `cube_wcs` (i.e. the WCS of the middle FFI), converts it to header format, and assigns it to the variable `wcs_header`. In this new WCS header, the `CRPIX1` and `CRPIX2` values are replaced with the calculated LOWER limit in the X and Y direction. From here the physical WCS keywords and keyword values are added. You can read more about these keywords in [NASA's FITS Standard Keyword Dictionary](https://heasarc.gsfc.nasa.gov/docs/fcg/standard_dict.html). [VERIFY:] `CRVAL1P` and `CRVAL2P` represent the coordinate values of our reference point in X and Y (respectively), and not the array location (like `CRPIX1` and `CRPIX2`), so `1` is added back to these values to remove the NumPy indexing.

Once these headers are declared and values are assigned to them, `wcs_header` is returned as a WCS object.

## `_fit_cutout_wcs`

## `_get_cutout_wcs_dict`

## `_get_cutout`

## `_update_primary_header`

## `_add_column_wcs`

## `_add_img_kwds`

## `_apply_header_inherit`

## `_build_tpf`

## `cube_cut`