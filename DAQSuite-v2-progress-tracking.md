## Release Objectives

The `v2.0.0` primary focus is the daq applications command interface.

1. Introduce a new interface to deliver commands to application/modules with a well defined set of parameters.
1. Provide tools to
   - define the parameter set from a schema and generate the corresponding C++ code from it
   - validate application/module configuration against the schema
1. Consolidate daq package structure and cmake files.

## Ingredients

| Package        | Current Branch/Tag | Expected update         | Reference Documentation                                                                                     | Responsible             |
| -------------- | ------------------ | ----------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------- |
| daq-buildtools | 1.2.1              | yes, switch to dbt+dcmk | [build instructions](https://github.com/DUNE-DAQ/daq-buildtools/blob/develop/docs/Compiling-and-running.md) | John, Alessandro        |
| daq-cmake      | develop            | private headers         | [cmake macros](https://github.com/DUNE-DAQ/daq-buildtools/blob/develop/cmake/DAQ.cmake)                     | John, Alessandro        |
| moo            | 0.4.1              | ?                       | [oschema functions](https://github.com/brettviren/moo/blob/master/moo/jsonnet-code/oschema.jsonnet)         | Brett                   |
| ers            | v1.0.0             | none                    |                                                                                                             | Alessandro              |
| cmdlib         | v1.0.0             |                         |                                                                                                             | Roland                  |
| restcmd        | master             | v1.0.0                  |                                                                                                             | Roland                  |
| filecmd        | master             | ?                       |                                                                                                             | Brett                   |
| appfwk         | develop            | v2.0.0                  | [cmd schema funcs](https://github.com/DUNE-DAQ/appfwk/blob/develop/schema/appfwk-cmd-make.jsonnet)          | Alessandro, Marco, Eric |
| listrev        | develop            |                         |                                                                                                             | Kurt                    |

## Schema and code generation

Add status and actons

- Feedback from Kurt/Marco

## moo

Add status and actons

## Command interface

The goal for the command interface and command facility infrastructure in the context of v2.0 is to provide simple and yest solid mechanism
to send commands to daq applications and modules, to support their development. The requirements of the command user interface are  
1. Define a command file format that describes a list of comamnd and the corresponding parameters to be sent to the daq application
1. Support for interactive mode and automatic command injection
1. Desirable: support for (python) scripting
1. Clear user instructions and recommendations

### `cmdlib`

- Insufficient user information provided in `README.md`. Expand or add a dedicated `doc/UserGuide.md` (or similar) document.
- Is the structure of command files for `stdinCommandFacility` available somewhere? 
- `v1.0.0` Tag is available, but the package version in CMakeLists.txt still declares version `0.0.0`
  ```cmake
  project(cmdlib VERSION 0.0.0)
  ```

### `restcmd`

- Minimal "getting started" information available in `README.md`, but in need of an update. Specifically:
   - `Building and running examples` are simplified by updating to the next version of dbt;
   - Missing specifications of command files. Clarify whether it's the same format used by `stdinCommandFacility`
   - `send-cmd.py` section should be proposed first. Curl remains a low-level tool for debugging (?) but is not the recommended choice of weapon;
   - Consider renaming `send-cmd` to `send-restcmd.py` for clarity;
   - Provide more details about the interactive mode;
   - Remove `python` from the `send-cmd.py` call examples as not needed (redundant with shebang+executable bit).
   - Consider creating
- Tag still pending. Current package version `0.0.0`
  ```cmake
  project(restcmd VERSION 0.0.0)
  ```

### `filecmd`

- Documentation consolidation is needed.
   - Missing "getting started" informations.  
     Some documentation is available as part of `ddrepl` [link](https://brettviren.github.io/dune-daq-repl/ddrepl.html) but should be made available in the repo README or in a separate`doc/` document.
   - Missing specifications of command files. Clarify whether it's the same format used by `stdinCommandFacility`
      - Differences between `json` and `jsonstream`?
- Clarify the role of `ddrepl`: external tool or should be moved into the repo?
   - if external, clarfify the scope.

- Tag still pending. Current package version `0.0.0`
  ```cmake
  project(restcmd VERSION 0.0.0)

  ```
### Testing instructions
- ???

## Monitoring Interaface
- Lola?

## Buildtools
* Documentation consolidation: `appfwk` wiki pages
   * Location possibly confusing?
   * Build instructions: OK
   * Running and testing: OK
   * Create DAQ Module + Running examples:
      * Split the 2 sections, expand on moo support
* DAQ functions documentation
   * `daq-cmake` README file: Relocate? Expand? Update?

### Python environment
* Integrated in the next dbt release.

### codegen integration
* John?

## Testing instructions
