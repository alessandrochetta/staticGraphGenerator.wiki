Welcome to the wiki, thank you to be here!

staticGraphGenertor aim is to generate a dependencies graph from a C++ project.

The main system is written in python, it uses a [flex](http://flex.sourceforge.net/) based _lexer_ to parse and tokenize the C++ source code. The lexer produces an xml file for each C++ file containing its tokens. The tokens are then analyzed by the parser, written in python, to find each declaration of instance. All the information gathered about the relations among the classes are stored in a Json file which is read by a Javascript application that represent the relations with a graph using [D3.js](http://d3js.org/) graphic library.

Here is the _parser.py_ flowchart

![Parser flowchart](https://github.com/alessandrochetta/staticGraphGenerator/blob/master/doc/parser_flowchart.png?raw=true)