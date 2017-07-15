> #### _On this page is listed more or less everything that was done in this project._

### 2017-07-03 to 2017-07-07

Read lecture notes, book chapter and paper

___
### 2017-07-10

Copied entire folder `OurGroupIpelets` to `old/OurGroupIpelets_SAVE`. Then
modified original folder; removed old files from `FCVD_HVD_Bisectors`.
Files removed:
  * `bisectors 2.cpp`
  * `bisectors very old.cpp`
  * `bisectors1.cpp`
  * `points-2.ipe`
  * `temp`
  * `inputs/*`

Created new folder TestIpelet to try creting an Ipelet from scratch. The only
needed files are:
  * test.cpp
  * lua/libCGAL_testIpelet.lua
  * CMakeLists.txt (copy of the file in `FCVD_HVD_Bisectors`)

___
### 2017-07-11
Copied example `simple_triangulation.cpp` ipelet from documentation and tried to
compile it and add it to Ipe. It works.
Took `min_cricle.cpp` example from CGAL documentation, converted it into Ipelet.
Both Ipelets are in `Test_Ipelets/`.

___
### 2017-07-12
Created `OurGroupIpelets/FSVD_L2/` folder with usual `lua/libCGAL_fsvd_l2.lua`,
`fsvd_l2.cpp` and copied `CMakeLists.txt` from other Ipelets.
Back to given FCVD_HVD_Bisectors Ipelet: implement FSVD here using envelopes.
Moved function FCVDStar to number 11, inserted FSVD as number 10. Added comments 
everywhere and corrected some spacing and indentation.

---
### 2017-07-13
Created new traits class that models `EnvelopeTraits_3` to give as traits to 
parametrise the [`Envelope_diagram_2`](http://doc.cgal.org/4.9.1/Envelope_3/classCGAL_1_1Envelope__diagram__2.html), 
which is the minimisation diagram of the lower/upper envelope of a set of 
surfaces.  
The class is in 
`OurGroupIpelets/FCVD_HVD_Bisectors/L2_segment_voronoi_traits_2.h` and is for 
now just a copy of `.../L2_voronoi_traits_2.h`. The added function 10, FSVD, 
just does the same as function 5 (FVD for points).

---
### 2017-07-14 to 2017-07-16
Discovered that the Ipelets API provided in CGAL has no function to draw 
parabolic arcs (needed in FSVD). Solution: just convert parabolic arcs into
many small segments (the smaller, the better).
Read about Traits classes and Kernels in CGAL, read documentation for 3D 
envelopes.