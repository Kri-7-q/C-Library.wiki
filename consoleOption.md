# Console Option Parser

A parser to get options from command line input. It is based on the GNU getopt. But it returns parsed options in an hash table. The whole code is written in C++ with the Qt framework.  
It takes the arguments from applications main() function. The parameter from main() are directly passed to the parser.  
If parsing has finished the parser returns a QHash<char, QVariant> map. These map contains all found options and their values. Values are converted to a given data type and stored in a QVariant object.
All options which a application expects must be defined. To define options use class OptionDefinition. Create one definition for each option. There are different types of options. Some options can take values. Others do not accept any value or they do simply switch a boolean value to true. Pack those definitions in a QList<OptionDefinition> and pass that list to the constructor of the option parser.  
Some applications take free arguments which are not introduced from an option. The parser takes such free arguments and stores them in a string list. A QStringList object is inserted into the QHash map with the key character '?'. If you request the value with the key '?' you will get a QVariant object. This QVariant object contains the QStringList with free arguments if there were some given through console input.  

## OptionDefinition class

This class has three constructors. The standard constructor should not be used. It is needed by the parser. The two other constructor can create fully initialised option definitions.  
  
<pre><code>
OptionDefinition();
OptionDefinition(const char option, const OptionType optionArgument, const QVariant::Type dataType = QVariant::String, const QString& formatString = QString(), const QString& longOption = QString());
OptionDefinition(const char option, bool* pSwitch, const QString& longOption = QString());
</code></pre>

#### Required constructor parameter:  

- __option__  
A single char value which represent the option. To parse an option like '-v' this value should be the character 'c'.  
  
- __optionArgument__  
This parameter can be one of three values.  
_NeedArgument_ if option MUST take a value. Parser stops with an error if no value is given to that option.  
_OptionalArgument_ if this option can take a value but do not need any value.  
_NoArgument_ if option do not take any value. If this option has a value the parser stops with an error.  
  
- __pSwitch__  
A pointer to a boolean value. This boolean will be set to true if this option was found.  

#### Optional parameter:  
- __dataType__  
Specifies a data type of a given value. Standard is QString if no other is set. The data type is one of QVariant types from the Qt framework.  
  
- __formatString__  
Some data types require a format string. The types QTime, QDate and QDateTime from Qt use format strings to parse a string for it.  
  
- __longOption__  
Each option can get a long name. They can be call from command line with the single character or with the long name. For instance the option '-f' can get a long name like 'file' with that name it can be call as '--file' from command line.  


## OptionParser class

<pre><code>
bool verbose = false;

QList<OptionDefinition> definitionList;
definitionList << OptionDefinition('a', NoArgument);
definitionList << OptionDefinition('l', OptionalArgument, QVariant::Int, QString(), QString("length"));
definitionList << OptionDefinition('w', NeedArgument, QVariant::Double);
definitionList << OptionDefinition('v', &verbose, QString("verbose"));
definitionList << OptionDefinition('t', NeedArgument, QVariant::Time, QString("h:mm"), QString("time"));

OptionParser parser(definitionList);
OptionTable optionTable = parser.parseParameter(argc, argv, 1);
</code></pre>

The above code example can parse an input like:  

<pre><code>
appName -a -l12 -w 0.34129 --verbose -t 12:34
appName -al12 -w0.34129 -v -t12:34
appName -al 12 -w 0.34129 --time 12:34 --verbose
appName -val12 -w0.34129 --time=12:34
</code></pre>

This will lead to a QHash<char, QVariant> map as follows:  
  
<table>
  <tr>
    <th>Key</th><th></th><th>Value</th>
  </tr>
  <tr>
    <td>a</td><td>---></td><td>QVariant()</td>
  </tr>
  <tr>
    <td>l</td><td>---></td><td>QVariant(12)</td>
  </tr>
  <tr>  
    <td>w</td><td>---></td><td>QVariant(0.34129)</td>
  </tr>
  <tr>  
    <td>t</td><td>---></td><td>QVariant(QTime(12:34))</td>
  </tr>
</table>  
  
and boolean value 'verbose' will be set to true.  
  
Free arguments can appear any where in the command line input. But they should not follow an option which can take a value. In that case the argument is set to the option as option argument.  
  
<pre><code>
appName -a hallo -w 12.567 fritz -l34 henk --verbose  
</code></pre>
  
In the above example are three free arguments. The strings 'hallo', 'fritz' and 'henk' are stored in a QStringList object. These string list object is wrapped from a QVariant and is to find in the OptionTable object (QHash). It can be retrieved with the hash key character '?'.  
