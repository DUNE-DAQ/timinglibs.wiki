1. If not already sourced, source `daq-buildtools/dbt-setup-env.sh`.
2. Configure the DUNE DAQ run environment by running the command `dbt-setup-runtime-environment`.
3. The timing python tools reply on the package, `click_didyoumean`. Install it by running the command: `pip install click_didyoumean`.
4. The environment variable, `PDT_TESTS`, is used by `timing-board-software` core library to locate PLL configuration files. It also used by the default `uhal` connnections file, `build/timing-board-software/config/etc/connections.xml` to find the relevant IPBus address maps. `PDT_TESTS` is also used to construct the connections file path specified in `timing/schema/timingtiming_job.jsonnet`. To set `PDT_TESTS` to its default location, source the script, `build/timing-board-software/scripts/setup-timing-env.sh`. This script also checks that all required python packages are available, and that no errors are detected in the python CLI tool `pdtbutler`.
5. Clone the `v2.0.0` tag, https://github.com/DUNE-DAQ/appfwk/releases/tag/v2.0.0, of the DUNE DAQ `appfwk` repository, https://github.com/DUNE-DAQ/appfwk. To make the instructions in the next step "copy and paste" compatible, clone the repository in the directory which contains the `daq-buildtools` directory.
6. The file `timing/schema/timing_job.jsonnet` describes the timing commands available to be injected via the DUNE DAQ `restcmd` interface. It also contains the configuration for the timing DUNE DAQ modules. Ensure the device names to be controlled by the timing DAQ modules are the correct ones. Ensure the connection file path specified is valid. To translate the `timing_job.jsonnet` file into a JSON file, navigate to `timning/schema` and execute the following command:
```
moo -M ../../../../appfwk/schema compile timing_job.jsonnet > timing_job.json
```
where `../../../../appfwk/schema`, is the schema directory of your instance of the DUNE DAQ `appfwk` repository.

7. Start an instance of the DUNE DAQ application, with a `restcmd` interface listening on the localhost port 12345, by executing the command
```
daq_application --commandFacility rest://localhost:12345
```
8. Start another session on the machine on which the DUNE DAQ application is running, and source `daq-buildtools/setup_dbt.sh`.
9. Navigate to your work area, and execute the commands below.
```
setup_runtime_environment
curl -O https://raw.githubusercontent.com/DUNE-DAQ/restcmd/dunedaq-v2.0.0/scripts/send-restcmd.py
```
10. To start the transmit end of the `restcmd` inteface, execute the command
```
python ./send-restcmd.py --interactive --file ./sourcecode/timing/schema/timing_job.json
```
At this point you should see the list of available commands, e.g. `init`, `start`, `conf`, `master_reset`.

11. To send a command, type the command you wish to send and press return. The sequence of commands to configure the timing DAQModules, and the reset the master hardware (TLU) is itemised below.
```
init
conf
start
master_io_reset
partition_configure
partition_enable
```
After the sending of each command, you should see the DUNE DAQ application responding via the session running the application.