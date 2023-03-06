# Introduction

The `make_cube.py` script houses two classes: `CubeFactory` and `TicaCubeFactory`. Both of these classes serve to generate a cube from a batch of TESS full frame images (FFIs) that correspond to a TESS sector/camera/CCD observation. There are two different productt (FFI) types that you can generate cubes from that are structurally different, which is why there is one class for each FFI type: `CubeFactory` will allow you to generate a cube from a batch of mission-delivered FFIs (SPOC FFIs) and `TicaCubeFactory` will allow you to generate a cube from a batch of TESS Image CAlibrator FFIs (TICA FFIs). There are advantages to using each type, which are outlined in the TESSCut API documentation. This wiki page will walk you through the `make_cube.py` functionality 

# CubeFactory 

This class functionality serves to take in a batch of mission-delivered (SPOC) full frame images and generate a 4-dimensional cube with them, which is then used by `CutoutFactory` to generate a cutout target pixel file for a designated target or set of coordinates. The main method of this class is `make_cube`, which calls upon the other methods to generate the cube and store it into a FITS file. The order upon which `make_cube` calls the methods is as follows: 

1. `__init__`
2. `_configure_cube`
3. `_build_info_table`
4. `_build_cube_file`
5. `_write_block`
6. `_write_info_table`

The functionality of each of these methods will be discussed briefly in the sections following. Should there be any questions/comments regarding this wiki page, please file an issue under the `Issues` tab in this repository or contact us through the Archive Help Desk at archive@stsci.edu.
 

## make_cube

# TicaCubeFactory 

## make_cube

## update_cube