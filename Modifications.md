> #### _On this page are listed all modifications done to the Ipelet FCVD-HVD-Bisectors._

## Recap
### Removed:
* `bisectors 2.cpp`
* `bisectors very old.cpp`
* `bisectors1.cpp`
* `points-2.ipe`
* `temp`
* `inputs/`

### Can also be removed (they are created by build process):
* `cmake_install.cmake`
* `CMakeCache.txt`
* `CMakeFiles/`
* `Makefile`
* `libCGAL_bisectors.so`

### Modified:
* `bisectors.cpp`

### Added:
* `CGAL/L2_segment_voronoi_traits_2.h`

## Specific

### Modifications to `bisectors.cpp`:
* moved `fn 10` (L_2 FCVD Star) to `fn 11`, added L_2 FSVD as function number 10. 
This is because L_2 FCVD Star did not have an implementation and was not listed in 
the Ipelet's functions description.
* modified every single instance of 
`"if one wants to display vertices of the VD as well, that's it"` to draw the points
using just `draw_in_ipe(p);`. Using the `bbox` did not work.

### Addition of file `CGAL/L2_segment_voronoi_traits_2.h`: