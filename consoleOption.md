#Console Option Parser

A parser to get options from command line arguments. All parsed options are returned in a QHash<char,QVariant> map. Except of switches. Some options just switch a boolean value to true.  
The option which are expected from an application must be defined first. Therefore use class OptionDefinition. An option definition can be fully initialised constructed with the given constructors. They are collected in a QList object and handed to the parser.  

##OptionDefinition

The standard constructor creates a invalid option definition. Such an invalid object is only used from the parser. It uses such an object to indicate that an option is satisfied and do not expect a value.
To define some options for an application use the other constructors.  
Do the following if you like to define an option like _-c_ which do not take any value.  
  
<pre><code>OptionDefinition option('c', NoArgument);</code></pre>

For an option _-b_ which take a integer value or not:  
  
OptionDefinition option('b', OptionalArgument, QVariant::Int);  
  
If an option should have a long name and take a string value for sure:  
  
OptionDefinition option('f', NeedArgument, Variant::String, String(), String("file"));  
  
This will match _-f fileName_ as well as _--file=fileNAme__ and _--file fileName_.  
