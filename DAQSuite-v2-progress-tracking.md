# Release Objectives

The `v2.0.0` primary focus is the daq applications command interface.

1. Introduce a new interface to deliver commands to application/modules with a well defined set of parameters.
1. Provide tools to 
   * define the parameter set from a schema and generate the corresponding C++ code from it 
   * validate application/module configuration against the schema
1. Consolidate daq package structure and cmake files.

# Ingredients

| Package        | Responsible             |
|----------------|-------------------------|
| daq-buildtools | John, Alessandro        |
| daq-cmake      | John, Alessandro        |
| moo            | Brett                   |
| ers            | Alessandro              |
| cmdlib         | Roland                  |
| restcmd        | Roland                  |
| filecmd        | Brett                   |
| appfwk         | Alessandro, Marco, Eric |
| listrev        | Kurt                    |

**Work in progress**