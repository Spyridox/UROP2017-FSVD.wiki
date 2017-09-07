> #### _On this page is listed more or less everything that was done in this project._

### 2017-07-03 to 2017-07-09

Read lecture notes, book chapter and paper

---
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

---
### 2017-07-11
Copied example `simple_triangulation.cpp` ipelet from documentation and tried to
compile it and add it to Ipe. It works.
Took `min_cricle.cpp` example from CGAL documentation, converted it into Ipelet.
Both Ipelets are in `Test_Ipelets/`.

---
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

---
### 2017-07-17
Converted `.../L2_segment_voronoi_traits_2.h` to use `Conic_traits` to be able
to use conic arcs. Implemented functions for distance between points and for 
distance between a point and a segment.
Implemented two functor objects in the traits class: the one that computes the
projected boundaries of a monotone surface (which in our case just returns an 
empty iterator, because our surfaces represent distance functions for segments 
and are infinite) and the one that makes a surface xy_monotone, which also does
nothing because our distance function surfaces are already xy_monotone.
Found a Parabola class, included it but the program does not compile because to
the `upper_envelope` function we are giving segments of a different kind than the
ones it uses inside.

---
### 2017-07-18
Went back to using linear kernel for the traits class, thinking that using the 
parabolas it would be just fine. However, it does not work, because we'd have to
convert the parabolic arcs to lists of segments directly at creation, and we would
lose accuracy.  
Branch on `approach/use-polycurve-traits` to try using again a different base 
traits class: `Arr_polycurve_traits_2`  
Branch on `apporach/use-approximated-arcs` to keep trying to use approximated arcs
already during computation. This branch is just used personally, not at work.

---
### 2017-07-19
Branch `approach/use-polycurve-traits` is now back to conic_traits, polycurve was 
not necessary. Renamed branch to `approach/use-conic-traits`.

---
### 2017-07-20
Added test to draw diagram vertexes. In the diagram, for now the intersection of
two distance function surfaces is a random parabolic arc from one segment's source
to the other segment's target.

---
### 2017-07-21 to 2017-07-23
Analysed parabola equation to be able to derive the coefficients from the 
supporting line of a segment (which is the directrix) and a point (the focus). The
result is in `doc/parabola.pdf`.

---
### 2017-07-24
Changed number types here and there, changed logic of `arc_to_segments` to not 
include a square root because the number types did not support it.
The current ipelet should "work" with two segments, in the sense that it draws a
circular arc defined by two endpoints of one segment and one endpoint of the other.
It does not work yet. Everything seems fine, except the actual drawing, which 
somehow ends up with no segment to draw.

---
### 2017-07-25
The list where to put the segments in the arc to segments conversion was passed by
value and not by reference. Now it works.
Started implementing construction of unbounded rays of plane bisector of two 
segments; using the convex hull of the segments' endpoints, it is possible to find 
the two pairs of points that are from the two different segments: the unbounded rays 
are inside the bisectors of these two pairs of points. The hull algorithm seems to 
not be working for now.

---
### 2017-07-26
Computing the hull works. For now the Ipelet draws the edges of the hull that connect
the two segments. These edges are the ones that are orthogonal to the unbounded
rays of the bisector.

---
### 2017-07-27
Drawing the connecting hull segments works also for intersecting segments thanks to 
a logic reordering. The "plane separation" lines for both segments are saved inside a 
pair of pairs (these lines are the four lines perpendicular to the endpoint of the 
two segments.

---
### 2017-07-28
The four "plane separation" lines are all oriented so that the inner part of the 
segment they refer to is on their right.

---
### 2017-07-31
The four lines referenced before were not actually oriented in the correct way, so 
that was fixed. For all unbounded rays, the "farthest" intersection with the four
lines (along the direction of the ray) is found, and the ray is made to start from 
there. The ray is then converted into a very long segment, so that it can be saved
in the diagram (because of the curve type that the `Arr_traits` class supports).

---
### 2017-08-02
For the next step we need to find the intersection of the parabolic arc with one of
the delimiter lines. To do this, we can inject the equation of the line in the 
equation of the supporting parabola to obtain a quadratic equation in x that we can
solve using CGAL. We obtain two values of `x` for each line, and we choose the 
"first" in the direction where the parabolic arc should be headed. We get the 
corresponding value of `y` easily by using the equation of the line.  
We can then construct the parabolic arc between the starting point of the ray found 
in the previous step and the intersection found in this step.

---
### 2017-08-03
The function that finds the intersection (that is the start point of the unbounded 
ray), called `find_unbounded_ray_start_point`, also returns some information about 
which endpoint of which segment generated the orthogonal line that was involved in 
the intersection.  
A `Parabola` class has been added to deal with the computation of intersections of 
an unbounded parabola with a line. It will also contains some functions to create 
bounded arcs, returning `Curve_2` objects.  
Most of what has been just said has still to be implemented.

---
### 2017-08-04
Implemented the intersections calculator in the `Parabola` class. In the future it
might be better to move this to a separate file.  
Also implemented `has_on` and `construct_parabolic_arc` methods.

---
### 2017-08-07
Finished description of parabola-line intersection in `doc/parabola.pdf`.  
Added methods to check whether a point is on the positive side or on the negative
side of the parabola (`Parabola` class); both methods call the `evaluate` method.  
After analysing more accurately the orientation of the directrix and of the
parabola, every coefficient in the construction of the parabola was changed sign,
so that the parabola and the directrix would have both the same orientation.  
This way, points on the parabola can be projected on the directrix to be sorted
according to which order they appear on the parabola.

---
### 2017-08-08
Logic change in function `find_unbounded_ray_start_point`, renamed to 
`find_unbounded_ray`: returns a pair with the Ray itself and information about
which segment endpoint has an orthogonal line that intersects the source of the
ray. This way we preserve information about the direction of the bisector.  
Added comments delineating the steps to compute the rest of the bisector.

---
### 2017-08-09
Implemented function to find the next (closest) intersection in a given direction,
starting from a specific point. It uses a helper function that given a point and a
list of points finds the closest point in the list and returns it.  
All instances where `k.construct_midpoint_2_object()(...)` was used are converted to
using the much simpler `CGAL::midpoint(...)`.

---
### 2017-08-10
We need converters of objects between different number types for some specific 
computations. They were added.  
The function to determine the position of a point with respect to the two segments 
was implemented (the two segments are represented by their couples of lines orthogonal
to their endpoints, which in the code are `Delimiter_lines`).

---
### 2017-08-11
Created function to determine "general" direction of a line, i.e. in a range of 180˚
around a given direction or in the other 180˚.  
Found out all assertions were deactivated in this code, found a way to reactivate them.
Corrected code according to now active assertions; most worked already.  
Start implementing function to get next intersection on a parabola (in the direction of 
the directrix of the parabola).

---
### 2017-08-14
Corrected parts of the constructor of a `Parabola`, added some debug printing. To see the
printing, start Ipe using the terminal by executing the script
`/Applications/Ipe.app/Contents/MacOS/ipe`.  
Finished implementing the next intersection method for a parabola; the Ipelet now draws
the two rays of the bisector, plus one of the first parabolic arcs.  
Started implementing method to get the tangent of a parabola at a given point.

---
### 2017-08-16
Finished method to find tangent, then implemented the other two cases in the loop that 
computes the different parts of the plane bisector for two segments.
Added prompt to ask the user for a precision value when converting the parabolic arcs to 
segments.  
The Ipelet works for drawing the bisector of two disjoint segments! (Some corner cases 
crash.)

---
### 2017-08-21
Implemented last two functors necessary to compute the upper envelope. With more than two 
segments everything seems to not work. This is because the bisector should be unlimited but
we have the "very long" segments as the unbounded rays.  
Tried implementing a boundary square, first for the easy case of the point VD (on branch
`approach/add-projected-boundary`), then applied the same thing for FSVD; it works somewhat
if all segments are horizontal or all vertical. It's not ok, and also pretty weird.  
It could be that this is due to having the boundary box and the non unbounded rays.

---
### 2017-08-22
Started abstracting construction of non-unbounded part of bisector (the `while` loop) so 
that it can be used for the intersecting case too (it has to run twice in that case).  
Also added two cases at the beginning of the bisector calculation to account for two 
degenerate cases (when both segments are a point or one is a point and the other is a 
segment; only the first one is implemented for now though).  

---
### 2017-08-23
Debugged for a long time to find a pretty bad bug in the `find_unbounded_ray` function.
The bug was corrected easily.

---
### 2017-08-24
Thinking the Ipelet didn't work correctly because of the use of a boundary instead of the 
unbounded rays, started changing to `Arr_algebraic_segments_traits_2` on branch
`approach/use-algebraic-segment-traits`. After reading the documentation more carefully,
realised that using this class would mean that the `X_monotone_curve_2` pieces of the
bisector would need to have integer x coordinates, which is not good. Abandoned the idea.

---
### 2017-08-25
Refactored some code to remove unused parts, also found a possible new cause of the 
errors in the Ipelet: it could be that everything is caused by the slight approximations 
of having some parts of the bisector just slightly disconnected; this is the case for the
internal straight parts of the bisector.  
In fact, after removing this approximation for the cases in which this internal part of 
the bisector was part of the bisector of two endpoints (being them both rational, the 
bisector is also rational), some more cases started working on the Ipelet.  
Also changed the bisector computation to keep all `Curve_2` objects stored in a list and
add them to the `OutputIterator` only at the end.

---
### 2017-08-28 to 2017-08-29
Implemented methods to get an approximated rational segment given an algebraic segment
and two arcs: the one that precedes it and the one that follows it.  
From the approximated rational segment then the supporting line is extracted, and the 
correct segment that connects the two curves is computed by using the `Curve_2` 
constructor that takes as parameters:
  * the coefficients of the supporting conic of the arc (so the ones of the line)
  * the orientation of the curve (collinear, since it's a segment)
  * the approximations of two endpoints of the curve (the endpoints of the original
    algebraic segment are given)
  * the coefficients of the supporting conic of the previous arc
  * the coefficients of the supporting conic of the following arc

This `Curve_2` constructor then creates the curve and finds by itself the correct
endpoints by finding the intersections of the supporting conic with the previous and
the next one that are closest to the given approximate endpoints.  
Of course, the precondition is that the supporting line of the found rational 
approximation of the algebraic segment intersects both the previous and the next 
conics given.  
A particularity of the bisector is that the exact segment between the two arcs (the
algebraic segment) intersects them both at a tangency point. Therefore, to make sure
that the supporting line of the rational approximation actually intersects the curves 
too, it suffices to look at the orientation of the two arcs and just either rotate or
move the algebraic segment up or down.  
The newly created curve has the new computed endpoints. The previous curve's target
endpoint is updated, as well as the next curve's source. This results in the three
pieces of the bisector to be completely connected.  
All of this is implemented in the methods:
  * `Rat_line_2 get_approximated_inner_segment_supporting_line(
      Alg_segment_2& segment,
      Curve_2& prev_arc,
      Curve_2& next_arc
    ) const;`
  * `static Rat_segment_2 slightly_rotate_segment(Alg_segment_2 s, bool ccw);`
  * `static Rat_segment_2 slightly_translate_segment(Alg_segment_2 s, bool up);`
  * `template <class K> static Quadrant general_direction(typename K::Segment_2 s);`
  * `static RT approximate_algebraic(AT n, bool up);`

---
### 2017-08-30
Modified computation of bisector approximation to deal with the cases in which the
parts that are supporting line bisectors are the first or last internal parts of the
bisector (i.e. just after the starting unbounded ray or before the ending unbounded ray).
In these cases the segment does not need to be approximated as it is just an extension of
the ray.  
Also changed the order in which the bisector parts are added to the `OutputIterator o`:
before, the rays (approximated to very long segments) were added already at the beginning;
now, all pieces of the bisector are added "in order".

---
### 2017-08-31
Added drawings for tests, duplicated the Ipelet to create the SVD counterpart (it just 
takes the lower envelope instead of the upper envelope).
Started creating better approximation of the bisector part that is a supporting line 
bisector in the case in which the segments intersect.
Modified computation to take into account bisector of two completely collinear 
segments, in which case the bisector is just a line.

---
### 2017-09-07 to 2017-09-08
Implemented approximation of part of bisector that is on the bisector of the two 
supporting lines of the two segments in the case in which the segments intersect. In this
case, there are two main parts of the bisector, and now they do not cross, but "touch"
at the intersections of the two segments, where they both make a right turn.

---
### 2017-09-08 to 2017-09-12
Wrote project report draw during spare time.

---
### 2017-09-12 to 2017-09-13
Wrote final version of project report. Sadly, the Ipelet only works for simple cases, and
even crashes in some specific cases for obscure reasons related to the 
`upper_envelope_3` (respectively `lower`) algorithm.