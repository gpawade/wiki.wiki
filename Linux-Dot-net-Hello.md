
## DNVM - dot net version manager
use dnvm to install different version of .NET Execution enviroment(DNX) on linux.
	$ dnvm
	$ dnvm list  # disiplay list of runtime


## DNX - .Net Execution environment
used to build & run the .net project.

	$ dnx run 	# run the console project
	$ dnx web 	# run web project 

## DNU - Dot Net Development Utility
	$ dnu build
	$ dnu restore 	# restore package
	

### Example

#### console

	$ yo aspnet console myconsole

	# myconsole
	$ cd myconsole
	$ dnu restore
	$ dnu build
	$ dnx myconsole

### Reference
[DNX project setup](https://docs.asp.net/en/latest/dnx/projects.html) 

