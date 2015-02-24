Welcome to the wiki, thank you to be here!

staticGraphGenertor aim is to generate a dependencies graph from a C++ project.

The main system is written in python, it uses a flex based lexer to parse and tokenize the C++ source code. The lexer produces an xml file for each C++ file containing its tokens. The tokens are then analyzed to find each declaration of instances. All the information gathered about the relations among the classes are then written in a Json file which is read by a Javascript application that represent the relations with a graph using the D3 graphic library.
