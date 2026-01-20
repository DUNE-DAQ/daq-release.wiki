# Spack Packages

* `Current`: what's in ext-v2.2, i.e. the externals used by our current nightlies
* `EXTFD_DEV_<YYMMDD>_A9`: what's in the still-in-development ext-v2.3 and used by that particular test build


|                | Current        | EXTFD_DEV_251230_A9 | EXTFD_DEV_260102_A9 | EXTFD_DEV_260103_A9 | EXTFD_DEV_260107_A9 | EXTFD_DEV_260109_A9* | EXTFD_DEV_260115_A9 |
|----------------|----------------|----------------|-----|------|---|---|----|
|abseil-cpp     |20240116.2      | " | " | " | " | " | " |
|boost | 1.85.0 | " | " | " | " | " | " |
|cetlib | 3.18.01 | " | " | " | " | " | " |
|cli11 | 2.3.2 | " | " | " | " | " | " |
|cmake | 3.26.3 | 4.1.2 | " | " | " | " | "* |
|cppzmq| 4.10.0 | " | " | " | " | " | " |
|cyrus-sasl| 2.1.28 | fddaq-v5.6.0 | " | " | 2.1.28* | " | " |
|dpdk| 22.11 | " | " | " | " | " | " |
|felix-software| fddaq-v5.3.0 | " | " | " | " | " | " |
|fmt| 8.1.1 | " | " | " | " | " | " |
|folly| 2024.12.02.00 | 2025.11.24.00 | " | " | " | " | " |
|gcc| 13.2.0 | 14.3.0 | " | " | " | " | " |
|gdb| 14.1 | 16.2 | " | " | " | " | " |
|glib| 2.78.3 | " | 2.80.5 | " | " | " | " |
|grpc| 1.65.1 | " | " | " | " | " | " |
|highfive| 2.9.0 | " | " | " | " | " | " |
|intel-tbb| 2021.9.0 | " | " | " | " | " | " |
|krb5| 1.20.1 | 1.21.3 | " | " | X* | " | " |
|librdkafka| 2.2.0 | " | " | " | "* | " | " |
|msgpack-c| 3.3.0 | " | " | " | " | " | " |
|ninja| 1.10.0 | " | " | " | " | " | " |
|nlohmann-json| 3.11.2 | 3.12.0 | " | " | " | " | " |
|numactl| 2.0.14 | " | " | " | " | " | " |
|openmpi | 5.0.3 | " | " | " | " | " | 5.0.9 |
|openssh| 9.7p1 | " | " | " | X* | X | X |
|openssl| 1.1.1t | " | " | " | X* | X | X |
|pistache| fddaq-v5.3.0 | fddaq-v5.6.0 | " | " | " | " | " |
|pkgconf| 2.2.0 | " | " | " | " | " | " |
|protobuf| 4.24.4 | " | " | " | " | " | " |
|pugixml| 1.12.1 | " | " | " | " | " | " |
|py-anyconfig| 0.9.11 | 0.14.0 | " | " | " | " | " |
|py-moo| 0.6.7 | " | " | " | " | " | " |
|py-pybind11| 2.12.0 | " | " | " | " | " | " |
|python| 3.10.10 | 3.11.14 | 3.12.12 | " | " | " | " |
|qt| 5.15.12 | " | " | " | " | " | " |
|rclone| 1.64.0 | " | " | " | " | " | 1.69.1 |
|trace| 3.17.14 | " | " | " | " | " | " |
|uhal| 2.8.1 | " | 2.8.18 | " | " | " | " |

# Notes on EXTFD_DEV_251230_A9

* I originally tried gcc 15.2.0, but `folly` `2025.11.24.00` doesn't compile under it due to its stricter rules about template resolution. The particular offending code is some container dating from 2020; if this doesn't get resolved in the next couple of months I'll consider filing an Issue for `folly`.
* I used Python `v3.11.x` rather than Python `v3.12.x` since `uhal` `v2.8.1` can't build under `v3.12.x`
* I needed to engage in extensive vendoring of packages thanks to the newer CMake complaining about excessively low version values in `cmake_minimum_version` calls which I needed to fix by patching these calls in package `CMakeLists.txt` files. In particular, for `felix-software`, I simply specified that it should continue using the "classic" CMake `v3.26.3`. 
* While there are new warnings which need to be addressed, I've confirmed that the integration tests work (https://github.com/DUNE-DAQ/daq-release/actions/runs/20608194141) and that it's possible to do things like build packages, run the sanitizer, etc. 

# Notes on EXTFD_DEV_260102_A9

The big change here is that I bumped Python from `v3.11.14` to `v3.12.12`. This required:
* Bumping to a more modern `uhal`, and then having to add a patch on top of it. The version bump hopefully won't be a problem; it's a minor, rather than major, version bump, [plus the release notes](https://ipbus.web.cern.ch/doc/user/html/software/releases/v2_8.html) look pretty innocuous.
* Vendoring `glib`, since the latest version available in the `builtin` for Spack 0.22.0 only works through Python 3.11.x

While this stack builds fine, note that [all the integration tests rapidly failed](https://github.com/DUNE-DAQ/daq-release/actions/runs/20663788233). The error message everywhere is `ModuleNotFoundError: No module named 'kafka.vendor.six.moves'`, which can hopefully be solved by bumping the version of the `kafka` Python package or making some changes to our own codebase. This underscores that through `EXTFD_DEV_260102_A9` I've only worked with the Spack-installed packages and haven't yet worked with the Python packages in our `.venv`. 

Also, a technical point about the build of `EXTFD_DEV_260102_A9`: In `felix-software` I'd originally hardwired a dependency on `v3.26.3` of CMake, but then `spack spec` failed to get all packages consistent. I removed this version requirement and it automatically built with `v3.23.1` (same version as it used for `cetlib`). It might be worth just rebuilding it at the command line with a `v3.26.3` dependency after running the `build-ext.sh` script. 

# Notes on EXTFD_DEV_260103_A9
This is identical to `EXTFD_DEV_260102_A9`, with one exception: I bumped the version of `kafka-python` from `2.0.2` to `2.3.0`, and that has [fixed the integration tests](https://github.com/DUNE-DAQ/daq-release/actions/runs/20679139585).

Subjecting this build to further tests, there's really only one showstopper, though there are plenty of annoying warnings that the bump to newer CMake and Python result in. 

## RdKafka error
More on the warnings in a moment; the showstopper is that, if you try to build a repo which depends on `RdKafka` in a work area (in practice, `erskafka` and `kafkaopmon`), you get an error:
```
/cvmfs/dunedaq.opensciencegrid.org/spack/externals/ext-v2.3/spack-0.22.0/opt/spack/linux-almalinux9-x86_64/gcc-11.4.1/binutils-2.42-7o72ksi4dkzlabij67uk3bmzouupx4mh/bin/ld: /cvmfs/dunedaq.opensciencegrid.org/spack/externals/ext-v2.3/spack-0.22.0/opt/spack/linux-almalinux9-x86_64/gcc-14.3.0/librdkafka-2.2.0-ty4camxalo32kc5jhqliifqn2yty7cjr/lib64/librdkafka.so.1: undefined reference to `sasl_client_new@SASL2_4.0
```
(and a few other similar ones). Of course, as is implied by the very existence of `EXTFD_DEV_260103_A9` on CVMFS, `erskafka` and `kafkaopmon` built fine as part of the nightly workflow. 

Concerning the warnings, I see the following:
## CMP0116 future deprecation
```
CMake Deprecation Warning at CMakeLists.txt:2 (cmake_minimum_required):
  The OLD behavior for policy CMP0116 will be removed from a future version
  of CMake.
```
Basically, at some point in the past, the default behavior of `add_custom_command` when called with a `DEPFILE` argument was changed. This is covered via the following description of policy 116, https://cmake.org/cmake/help/latest/policy/CMP0116.html. Thanks to https://github.com/DUNE-DAQ/daq-buildtools/issues/194, from a couple years ago `dbt-build` is told to use the old behavior, but now CMake is informing us that someday in later versions we won't even have this option. The only place in the code where `DEPFILE` is used with `add_custom_command` is in `moo.cmake`; since we may just get rid of moo before _again_ bumping CMake at some point in the future, I don't want to burn too many cycles on this, but it may be a simple fix.

## Various warnings about how `find_package` is called
Two things that jump out are, when I run `dbt-build` CMake tells me that I may need to set a couple of policies to `OLD` if I want to retain the same behavior when calling `find_package` in a couple of places. One that stands out is our code calling `find_package` on Boost (apparently, arguments are now supposed to be all upper case) and then how `pybind11` is calling `find_package` on Python. Some combination of (1) CMake policy setting, (2) patches and/or version bumps (for externals, like `py-pybind11`), and (3) updating how we call `find_package` in our DUNE-DAQ `CMakeLists.txt` files should handle this.

## `zope.*` warnings when regression tests are run

This doesn't register as an error when we run our regression tests, as you can see when I pointed out that all regression tests passed for `EXTFD_DEV_260103_A9`. But you do see this at the bottom:
```
 /cvmfs/dunedaq.opensciencegrid.org/spack/externals/ext-v2.3/spack-0.22.0/opt/spack/linux-almalinux9-x86_64/gcc-14.3.0/py-setuptools-69.2.0-wkcey76wtdjken3ted5uz53plpoe2vue/lib/python3.12/site-packages/pkg_resources/__init__.py:2832: DeprecationWarning: Deprecated call to `pkg_resources.declare_namespace('zope')`.
```
Basically, newer versions of Python deal with namespaces differently, and Python `3.12.12` is complaining about how `zope.*` packages are handled. `zope.interface` and `zope.event` are needed by `gevent`, which in turn is needed by `connectivityserver`; solving this may just involve bumping to a newer version of `gevent` (recall that almost all our Python packages in our virtual environment aside from `kafka-python` are as-of-yet unchanged from their externals v2.2 versions)

## Complaints about python code in `dbt-build --lint`
Basically, linting proceeds fine, but there are complaints from Python 3.12.12 to this effect:
```
/home/nfs/jcfree/EXTFD_DEV_260103_A9/styleguide/cpplint/dunecpplint.py:202: SyntaxWarning: invalid escape sequence '\.'
  exclude_files=.*\.cc
/home/nfs/jcfree/EXTFD_DEV_260103_A9/styleguide/cpplint/dunecpplint.py:1134: SyntaxWarning: invalid escape sequence '\D'                              
  "C:\Documents and Settings\..." or "/home/username/..." in them and thus
/home/nfs/jcfree/EXTFD_DEV_260103_A9/styleguide/cpplint/dunecpplint.py:57: DeprecationWarning: module 'sre_compile' is deprecated
  import sre_compile
```
It's not top of my priority list, but I'll put in a PR for this before releasing externals v2.3 to the general public. 

# Notes on EXTFD_DEV_260107_A9

The big change here is that the RdKafka error I mentioned in `EXTFD_DEV_260103_A9` is solved. Basically, it was having trouble finding the shared object library provided by `cyrus-sasl`, and I solved this simply by dropping `cyrus-sasl` back to its original version, 2.1.28. Note that in order to do so I had to add a patch which added an `#include` of `time.h`; while older versions of gcc were OK with this, gcc 14.3.0 complained. 

Another change is that CMake 4.1.2 was being built with `openssh` as a Spack dependency; I updated its `package.py` to make it crystal clear to it that, if needed, it should use system `openssh`. `openssh`, `krb5` and `openssl` as Spack packages are now only temporarily installed as they are dependencies of the Spack `git` package, and since everywhere it's used the Spack `git` package is a build-only dependency, I can uninstall `openssh`, `krb5` and `openssl` before exporting the externals to `/cvmfs` or our externals image (e.g., `ghcr.io/dune-daq/alma9-slim-externals:v2.3W`). For these reasons I've given them `X`'s in the column for this test build in the spreadsheet at the top of this document. 

# Notes on EXTFD_DEV_260109_A9

For this iteration of the externals test build, the Python packages' versions were bumped. As you can see from the spreadsheet at the top of this document, as compared to `EXTFD_DEV_260107_A9`, all the Spack packages were the same version. The versions used in the bump were determined by applying `poetry install` in a directory with the `scripts/version_surveys/pyproject.toml` from the `abf9daa8594b26cd031a8eb4b9b3386fc61fdcdb` commit of the `johnfreeman/issue510_externals_v2.3` copied into it, and with Python v3.12.12 from Spack loaded. Notice that in general my policy was to let versions float upwards where possible, with a couple of exceptions (e.g., I didn't change the versions of `grpcio` and the other packages which I'd bumped back in the fall on CCM's request, https://github.com/DUNE-DAQ/daq-deliverables/issues/197). Notice also that I tended to just include directly-imported packages in the `pyproject.toml`, and that a few packages were dropped and a few were added, as befitting a year of Python codebase development. More details are given in the comment for commit `60742c7f76a423878755676f1a3125be17e33cb7`.

Note that with the bump of the Python externals, the `zope.*` warnings I mentioned in the discussion of `EXTFD_DEV_260103_A9` are now gone. 

A side-by-side comparison of the Python external packages is:

|                | Current        | EXTFD_DEV_260109_A9|
|------|-------|------|
|click | 8.1.7 |8.3.1|
|click-didyoumean | 0.3.1|" |
|click-shell | 2.1|" |
|colorama |0.4.6|" |
|Flask |3.1.0|3.1.2|
|Flask-Caching |2.3.0|2.3.1|
|Flask-HTTPAuth |4.8.0|"|
|Flask-SQLAlchemy |3.1.1|"|
|GitPython |3.1.46 |" |
|googleapis-common-protos |1.70.0|"|
|grpcio |1.75.0|"|
|grpcio-status |1.75.0|"|
|grpcio-tools |1.75.0|"|
|gunicorn |23.0.0|"|
|h5py | 3.12.1 |3.15.1|
|httpx | 0.27.2 |0.28.1|
|ipython | X |9.9.0|
|Jinja2 | 3.1.4 |3.1.6|
|kafka-python |2.0.2|2.3.0|
|kubernetes |31.0.0|34.1.0|
|lxml|5.1.0|6.0.2|
|matplotlib|3.9.2|3.10.8|
|next-asyncio|X |1.6.0|
|num2words|0.5.13|0.5.14|
|numpy|2.1.3|2.4.0|
|pandas|2.2.3|2.3.3|
|paramiko|4.0.0|"|
|pexpect|4.9.0|"|
|protobuf|6.32.1|6.33.2|
|psutil|6.1.0|7.2.1|
|PySocks|1.7.1|"|
|PyYAML|6.0.2|6.0.3|
|pytest|8.3.3|9.0.2|
|python-ipmi|0.5.7|0.5.8|
|pytz|2024.2 |2025.2|
|requests|2.32.3|2.32.5|
|rich|13.9.4|14.2.0|
|rsa|4.9|4.9.1|
|setuptools|65.5.0|80.9.0|
|sh|2.1.0|2.2.2|
|textual|0.87.1|7.0.2|
|textual_dev|1.8.0|"|
|types-grpcio|1.0.0.20251009|"|
|types-protobuf|6.32.1.20251210|"|
|tqdm|X|4.67.1|

# Notes on EXTFD_DEV_260115_A9

Home stretch. Here, I opportunistically bumped the versions of `openmpi` and `rclone`. I also looked into bumping the version of `dpdk`, but `23.03` didn't build out-of-the-box with `gcc 14.3.0` and it's late enough in this project that I didn't think playing with flags, patches, etc. to get it to build is worth the time and risk. 

Note also that I added a patch to CMake `4.1.2` intended to suppress the deeply-annoying `CMP0116` warning I mention earlier. It's not perfect, but it's an improvement. 

Integration tests (continue to) [pass](https://github.com/DUNE-DAQ/daq-release/actions/runs/21037117774)

At this point, I believe my focus can shift to making changes to the `daq-buildtools` and `styleguide` repos to minimize warnings brought on by the version bumps (especially of CMake). 

_Update, Jan-20-2026_

PRs for the changes I mention right above are available:

https://github.com/DUNE-DAQ/daq-buildtools/pull/330

https://github.com/DUNE-DAQ/styleguide/pull/17
