#  **DUNE DAQ Spack: First results**

These tests are based on the [DUNE-DAQ](https://dune-daq.github.io/dunedaq-spack) document. 

## **Hardware structure**

Centos7 VM machine

### First setup

* Clone the Spack software (v 0.16.1)

> git clone https://github.com/spack/spack.git

> source spack/share/spack/setup-env.sh

* Clone the DUNE DAQ repository

> git clone https://github.com/DUNE-DAQ/dunedaq-spack.git

> spack repo add dunedaq-spack


***

## Building the packages

The set of packages that has been built is included in the [release-manifest](https://github.com/DUNE-DAQ/daq-release/blob/develop/configs/dunedaq-v2.2.0/release_manifest) documentation The fist package to build is the compiler gcc8.2.0 with no additional FLAGS or OPTIONS

spack install gcc@8.2.0

In addition, the cmake 3.17.2 version has been also built (version included in the previous manifest list)
