1. If not already sourced, source `daq-buildtools/dbt-setup-env.sh`.
2. Navigate into your work area, and configure the DUNE DAQ run environment by running the command `dbt-setup-runtime-environment`.
3. The timing python tools reply on the package, `click_didyoumean`. Install it by running the command: `pip install click_didyoumean`.
4. The environment variable, `PDT_TESTS`, is used by `timing` core library to locate PLL configuration files. It also used by the default `uhal` connections file, `build/timinglibs/config/etc/connections.xml` to find the relevant IPBus address maps. `PDT_TESTS` is also used to construct the connections file path specified in `timinglibs/python/timinglibs/timing_app_confgen.py`. To set `PDT_TESTS` to its default location, source the script, `build/timinglibs/scripts/env.sh`. This script also checks that all required python packages are available, and that no errors are detected in the python CLI tool `pdtbutler`.
5. To send commands to the DUNE DAQ application, you will need a configuration file describing what commands are available to send. `timinglibs/python/timinglibs/timing_app_confgen.py` is a python script which generates such a configuration file. To generate a configuration file which is suitable for running the timing DAQ modules at ProtoDUNE, execute the following command
```
python -m timinglibs.timing_app_confgen.py
```
This will generate the configuration file `timing_app.json` in the same directory as the one in which the command was executed. There are a number of configuration parameters that can passed via options to the command above. These are described here: https://github.com/DUNE-DAQ/timinglibs/wiki/Configuration-generation-via-python.

6. Start an instance of the DUNE DAQ application, with a `restcmd` interface listening on the localhost port 12345, by executing the command
```
daq_application --name timing_app --commandFacility rest://localhost:12345
```
7. Start another session on the machine on which the DUNE DAQ application is running, and prepare your running environment (same commands as above).
8. To start the command transmit end of the `restcmd` interface, execute the command
```
send-recv-restcmd.py --interactive --file timing_app.json
```
At this point you should see the list of available commands, e.g. `init`, `start`, `conf`, `master_io_reset`.

9. To send a command, type the command you wish to send and press return. The sequence of commands to configure the timing DAQModules, and the reset the master hardware (TLU) is itemised below.
```
init
conf
start
master_io_reset
master_set_timestamp
partition_configure
partition_enable
```
After the sending of each command, you should see the DUNE DAQ application responding via the session running the application.