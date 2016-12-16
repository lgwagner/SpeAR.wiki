``# Description

Imports allow specifications to reference elements in other files. Using an import statement allows the user to import a [Definitions]() file, or another [Specification](). Performing an import will make elements of the imported file visible to the importing specification.

# Example
Consider the following example specification:

`Specification imports`

`Imports:`
	`import "import_definitions.spear"`

`Inputs:`
	`a : meters_int`

`Outputs:`
	`z : meters_int`

`Assumptions:`
	`a0: a >= 0 m`

`Requirements:`
	`r0: z == a + c1 `
	
`Properties:`
	`p0: z > a`

* units of meters
* a type called meters (an integer base type, with attached units of meters)
* a constant which is 1 meter

The importing specification can then reference elements from the imported file as if they were defined locally. In the above example, you can see that input *a* is of type *meters_int* which is defined in the imported definitions file. Similarly assumption *a0* references the unit *meters* from the definitions file, and requirement *r0* imports constant *c1* from the imported definitions file.

# Scoping
TBD

# Rules
Specifications can import other specifications or definitions files. 

Definitions files may import other definitions files, but should not import other specifications. This is not enforced by the tool, but the utility of importing a specification from a definition is questionable at best.

