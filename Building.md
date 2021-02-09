# Building

The `timing` package relies on the DUNE DAQ package currently known as `timing-board-software`, https://github.com/DUNE-DAQ/timing-board-software. At the moment this package is only available from source. Instructions on how to include this package in the build process are included below.

1. Prepare your work area as per instructions given here: https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v2.2.0.
2. Uncomment the product directory, `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev`, from the list `dune_products_dirs`, in your work area's `dbt-settings` file.
3. Add the following product to your `dune_products` list in your work area's `dbt-settings` file.
```
"uhal v2_8_0 e19:prof"
```
4. Clone this repository into the `sourcecode` directory of your work area.
5. Clone the branch, `feature/migration_to_dunedaq_package`, of https://github.com/DUNE-DAQ/timing-board-software, in your work area's `sourcecode` directory.
6. Append the `timing-board-software` and `timing` package names to the variable `build_order` defined in `sourcecode/dbt-build-order.cmake`. Ensure `timing-board-software` precedes `timing`.
5. Run the command `dbt-setup-build-environment` to set up your build environment.
7. Navigate into `sourcecode/timing/schema`, and execute the script `generate.sh`. This creates the header files containing the `timingcmd` structures.
8. To build the two packages, run the command, `dbt-build.sh --install`.