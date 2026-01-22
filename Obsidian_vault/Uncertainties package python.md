### Definition
A package for python which automatically calculates the uncertainty of math and prints accordingly.

### Basic uncertainty numbers
the package uses ufloat objects:

	import uncertainties as unc
	x = unc.ufloat(2,0.1)
where:

	x.nominal_value
	x.std_dev
accesses the best guess-value 2 and the uncertainty +/- 0.1.

### functions for math
the package includes mathematical functions for more advanced calculations using the ufloat objects.

	import uncertainties.umath as uncmath
where 

	uncmath.sin(x)

returns the correct uncertainty and value for the object x.
