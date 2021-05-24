This page provides information for developers interested in building and managing the Xconf Log Server.

# Go Build Instructions

These instructions are for building Xconf Log Server on the Ubuntu 18.04 LTS 64-bit platform.

## Dependencies

* Go version 1.16
* Other go modules are defined by the _go.mod_ and _go.sum_files.

## Command-line

To build the **logserver** executable, do the following:

~~~~
$ go build -o logserver ./...
~~~~

# Docker Build Instructions

A **_Dockerfile_** is also provided for building the server. It is located in the _**docker**_ sub-directory.