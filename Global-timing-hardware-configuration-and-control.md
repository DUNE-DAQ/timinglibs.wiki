In general, timing master hardware only needs to be configured after a cold boot. Once done, generally, it is only the timing partitions which need to be configured between runs. To this effect, a dedicated configuration generation script has been created, `daqconf_global_gen`. The script generates configuration for the `TimingHardwareInterface` module which receives commands from different `TimingController`s and makes the appropriate calls to the timing hardware. Each `TimingController` module is responsible for a particular functional block of timing hardware, e.g. master, HSI, endpoint. `daqconf_global_gen` can also generate configuration for a `TimingMasterController` which is able to configure a timing master, post cold-boot.

## Timing hardware interface configuration
The relevant options for the configuration of the timing hardware interface module are outlined below. This module is always instantiated and acts as the gateway to timing hardware, e.g. for master hardware control, timing partition control or HSI firmware control.

* `--host-thi`, Host to run the (global) timing hardware interface app on
* `--port-thi`, Port to host running the (global) timing hardware interface app on
* `--timing-hw-connections-file`, Path to timing hardware connections file
* `--hsi-device-name`, Name of HSI device for which the thi should collect opmon info
* `--master-device-name`, Name of timing master device for which the thi should collect opmon info

## Timing master controller configuration
The relevant options for the configuration of the timing master controller module are outlined below. This module is instantiated if the parameter `master-device-name` is not an empty string. The controller performs the `IO` hardware layer configuration of the timing master on the run control command `conf`.

* `--host-tmc`, Host to run the (global) timing master controller app on
* `--master-device-name`, Name of timing master device for which the thi should collect opmon info
* `--master-send-delays-period`, Master controller continuously send delays period [ms] (to all endpoints). 0 for disable
* `--master-clock-file`, Path to custom PLL config file for master device
* `--master-clock-mode`, Fanout mode for master device

## Example of commands to generate configs

### `daqconf_global_gen --host-thi np04-srv-012 --host-tmc np04-srv-012 --master-device-name PROD_MASTER_VDC_CH global_conf`

Timing hardware interface running on np04-srv-012 able to process timing hardware commands. It will collect op mon info for `PROD_MASTER_VDC_CH`.
Timing master controller running on np04-srv-012 which will configure `PROD_MASTER_VDC_CH` on `conf`.
In this case, PROD_MASTER_VDC_CH is both master and HSI, so no separate configuration of the HSI `IO` hardware layer is needed.

### `daqconf_global_gen --host-thi np04-srv-012 global_conf`

Timing hardware interface running on np04-srv-012 able to process timing hardware commands. No collection of op mon info from hardware devices
No control of timing master.

### `daqconf_global_gen --host-thi np04-srv-012 --host-tmc np04-srv-012 --master-device-name PROD_FANOUT_2 --hsi-device-name NP02_HSI  global_conf`

Timing hardware interface running on np04-srv-012 able to process timing hardware commands. It will collect op mon info for `PROD_FANOUT_2` and `NP02_HSI`.
Timing master controller running on np04-srv-012 which will configure `PROD_FANOUT_2` on `conf`.
In this case, master and HSI, so separate configuration of the HSI `IO` hardware layer of `NP02_HSI` is needed.
