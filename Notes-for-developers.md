Only functions with a hyphen in their name will be made available to users. There are functions in this module without hyphens in their name. These functions are either meant to be used internally for the module only or a functions that are not yet ready for the users but whose code I wanted to make available.


A note about what to return from the functions:
I aim to always return a powershell object or an array list of objects from each function. The purpose of this is to ensure that when Palo Alto changes field names in the data their API returns that user scripts or internal functions to this module that expect data formatted in a certain way will always receive it that way. I hope to at least partially mitigate backwards compatibility issues by returning data in this way.