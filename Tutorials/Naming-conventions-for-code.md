# Table of Content
- [Table of Content](#table-of-content)
- [Introduction](#introduction)
- [Variable declaration](#variable-declaration)
- [Variable casing](#variable-casing)
- [Class members](#class-members)
  - [Fields](#fields)
  - [Constants](#constants)
  - [Properties](#properties)
  - [Methods](#methods)

# Introduction
The general rules of this naming convention is derived from the [Microsoft standards](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names).

As a general rule, try to be descriptive when naming classes and class members. The same goes for function and block scoped local variables.

Bad example:
`var a = b + c`

Good example:
`var weeklyWage = dailyWage * numOfDaysPerWeek`

# Variable declaration
The usage of the "`var`" implicit variable keyword is allowed and encouraged.

# Variable casing
Local or function scoped variables should be in (lower) CamelCase. E.g. `var lowerCaseVariable = 10;`

# Class members
## Fields
Private fields should be in (lower) CamelCase with a leading underscore. E.g. `string _myStringField = "Something smells funny."`
The usage of public fields should be kept to the minimum, only in very specific use cases. Consider marking them readonly or use constants instead.
In case that they have to be used, their naming should be the same as private fields without the leading underscore.

## Constants
Constants should be named in full capital snake casing. E.g. `MAX_ALLOWED_DAYS_IN_PRISON = 5;`

## Properties
Properties should always be public and their naming should be in (upper) CamelCase. E.g. `MyProperty`

The usage of public getters and private setters are encouraged instead of encapsulating a field. E.g. `public bool DidSheSayYes { get; private set; }`

## Methods
Method names should also be in (upper) CamelCase regardless of their access modifiers (public, protected or private).