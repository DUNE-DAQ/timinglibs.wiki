The `timinglibs` package relies on the DUNE DAQ package currently known as `timing`, https://github.com/DUNE-DAQ/timing. At the moment this package is only available from source. Instructions on how to include this package in the build process are included below.

1. Prepare your work area as per instructions given here: https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v2.3.0.
2. Uncomment the product directories below from the list `dune_products_dirs`, in your work area's `dbt-settings` file.
```
/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev
/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products
```
3. Add the following product to your `dune_externals` list in your work area's `dbt-settings` file.
```
"uhal v2_8_0 e19:prof"
```
4. Clone this repository into the `sourcecode` directory of your work area.
5. Clone the branch, `feature/migration_to_dunedaq_package`, of https://github.com/DUNE-DAQ/timing, in your work area's `sourcecode` directory.
6. Append the `timing` and `timinglibs` package names to the variable `build_order` defined in `sourcecode/dbt-build-order.cmake`. Ensure `timing` precedes `timinglibs`.
7. Run the command `dbt-setup-build-environment` to set up your build environment.
8. To build the two packages, run the command, `dbt-build.sh --install`.