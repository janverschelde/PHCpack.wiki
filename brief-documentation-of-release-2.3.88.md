Version 2.3.88 of PHCpack was compiled with GNAT GPL 2014 compiler.

As reported by github user berceanu, compiler warnings in the previous 
version of the code became errors when Ada 2012 was turned on as the
default mode of the compiler.  This release fixes this issue along with
the resolution of all compiler warnings to build phc.

The interface code to MATLAB and Octave contains a patch provided by
Bor Plestenjak, available in the directory Octave, as PHClab 1.0.3.

Following a visit of Abraham Martin del Campo, the code in PHCpack
for the Littlewood-Richardson homotopies improved and version 0.1.8
of phcpy exports a basic version for solving Schubert problems
defined by three general conditions.