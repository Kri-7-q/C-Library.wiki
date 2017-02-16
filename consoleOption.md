#Console Option Parser

A parser to get options from command line arguments. All parsed options are returned in a QHash<char,QVariant> map. Except of switches. Some options just switch a boolean value to true.  
The option which are expected from an application must be defined first. Therefore use class OptionDefinition. An option definition can be fully initialised constructed with the given constructors. They are collected in a QList object and handed to the parser.  

##OptionDefinition

The standard constructor creates a invalid option definition. Such an invalid object is only used from the parser. It uses such an object to indicate that an option is satisfied and do not expect a value.
To define some options for an application use the other constructors.  
  
<pre><code>
OptionDefinition();
OptionDefinition(const char option, const OptionType optionArgument, const QVariant::Type dataType = QVariant::String, const QString& formatString = QString(), const QString& longOption = QString());
OptionDefinition(const char option, bool* pSwitch, const QString& longOption = QString());
</code></pre>

Required constructor parameter:  
-------------------------------
__option__  
Here it needs a character which represent the option. For instance if parser should recognise an option like '-d' the character 'd' should be given.  
  
__optionArgument__  
This is an enum type. It could be one of: NeedArgument, OptionalArgument and NoArgument.  
_NeedArgument_ means that this option requires a value. To this option MUST follow a value in the console input.  
_OptionalArgument_ means that this option can take a value but it is not necessary to provide a value to this option.  
_NoArgument_ means that this option do not take any value.  
  
Optional parameter:  
-------------------
_dataType_ specifies which type of value does this option take. It can be one of Qt's QVariant types. A parsed value will be converted to that data type.  
  
__formatString__ can be required of some options to parse the value. Qt's classes QTime, QDate and QDateTime can handle such format strings to parse a value.  
  
__longOption__ gives this option a long name. For instance an option '-f' can also be called with '--file' if the long name 'file' is given.  
