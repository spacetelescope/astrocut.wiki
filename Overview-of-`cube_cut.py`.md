# Introduction

This wiki page will walk you through the functionality of `cube_cut.py`'s classes

# CutoutFactory 

The `CutoutFactory` class takes in a TESS observation cube (of product type SPOC or TICA) and outputs a cutout file formatted similarly to a TESS target pixel file. The cutout file contains cutouts of the FFIs from the cube stack. The main method of `CutoutFactory` is `cube_cut`. 

## `__init__`

This method declares an attribute called `img_kwds` which contains image header keywords that will be available in the cutout target pixel file, as well as other attributes which will be called later in the class.  

## `_parse_table_info`

For the WCS alignment, the FFI in the middle of the FFI stack is selected to be the reference image from which the WCS information is taken. In this method, the middle FFI is selected, and its WCS information is extracted and assigned to the attribute `cube_wcs`. The image header keywords from this FFI are also taken and assigned to the respective keywords in the `img_kwds` attribute.

## `_get_cutout_limits`

## `_get_full_cutout_wcs`

## `_fit_cutout_wcs`

## `_get_cutout_wcs_dict`

## `_get_cutout`

## `_update_primary_header`

## `_add_column_wcs`

## `_add_img_kwds`

## `_apply_header_inherit`

## `_build_tpf`

## `cube_cut`