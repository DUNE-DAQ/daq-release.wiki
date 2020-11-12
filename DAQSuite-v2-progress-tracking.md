## Release Objectives

The `v2.0.0` primary focus is the daq applications command interface.

1. Introduce a new interface to deliver commands to application/modules with a well defined set of parameters.
1. Provide tools to 
   * define the parameter set from a schema and generate the corresponding C++ code from it 
   * validate application/module configuration against the schema
1. Consolidate daq package structure and cmake files.

## Ingredients

| Package        | Current Branch/Tag | Expected update                                | Reference Documentation                                                                             | Responsible             |
| ---            | ---                | ---                                            | ---                                                                                                 | ---                     |
| daq-buildtools | 1.2.1              | daq-buildtools/daqcmake split, moo integration | [cmake macros](https://github.com/DUNE-DAQ/daq-buildtools/blob/develop/cmake/DAQ.cmake)             | John, Alessandro        |
| moo            | 0.3.0              |                                                | [oschema functions](https://github.com/brettviren/moo/blob/master/moo/jsonnet-code/oschema.jsonnet) | Brett                   |
| ers            | v1.0.0             | none                                           |                                                                                                     | Alessandro              |
| cmdlib         | v1.0.0             |                                                |                                                                                                     | Roland                  |
| restcmd        | master             |                                                |                                                                                                     | Roland                  |
| filecmd        | master             |                                                |                                                                                                     | Brett                   |
| appfwk         | devel              |                                                | [cmd schema funcs](https://github.com/DUNE-DAQ/appfwk/blob/develop/schema/appfwk-cmd-make.jsonnet)  | Alessandro, Marco, Eric |
| listrev        | devel              |                                                |                                                                                                     | Kurt                    |


## Schema and code generation
Add status and actons
* Feedback from Kurt/Marco

## moo
Add status and actons

## Command interface
Add status and actons

### cmdlib
### restcmd
### filecmd
### Testing

## Buildtools
Add status and actons

### Python environment
### codegen integration

## Testing instructions
