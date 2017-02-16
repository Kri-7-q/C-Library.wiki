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
