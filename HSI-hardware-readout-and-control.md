The configuration generator, `daqconf_multiru_gen` is able to produce a configuration for reading out `HSI` hardware. The readout of `HSI` hardware is enabled via the flag, `--use-hsi-hw`. If this flag is used the following options need to be set correctly.

* `--hsi-hw-connections-file`, Connections file containing the HSI device entry
* `--hsi-device-name`, Real HSI hardware only: device name of HSI hw
* `--hsi-readout-period`, Real HSI hardware only: Period between HSI hardware polling [us]
* `--ttcm-s1`, Timing trigger candidate maker accepted HSI signal ID 1
* `--ttcm-s2`, Timing trigger candidate maker accepted HSI signal ID 2

`daqconf_multiru_gen` also supports controlling the `HSI` device. This is enabled via the flag, `--control-hsi-hw`. If this flag is used in combination with `--use-hsi-hw`, the following parameters along with ones above need to be configured correctly.

* `--host-global`, the host where the global timing hardware interface application is running
* `--port-global`, the port of the connection to the global timing hardware interface application
* `--hsi-endpoint-address`, Timing address of HSI endpoint
* `--hsi-endpoint-partition`, Timing partition of HSI endpoint
* `--hsi-re-mask`, Rising-edge trigger mask
* `--hsi-fe-mask`, Falling-edge trigger mask
* `--hsi-inv-mask`, Invert-edge mask
* `--hsi-source`, HSI signal source; 0 - hardware, 1 - emulation (bits 31-1: trigger timestamp bits, bit 0: periodic randoms)

`N.B.` If the `HSI` hardware has been configured to be in `emulation` mode, the rate at which bit 0 of the `HSI` signal map is asserted is set by the `daqconf_multiru_gen` parameter, `trigger-rate-hz`. This parameter is used to calculate another parameter, `trigger-interval-ticks`, which is actually the parameter used to set the rate of `HSI` bit 0. This configuration is applied at the commands, `conf`, `start`, and `resume`, where the parameter can be overwritten with commands `start` and `resume` (via a `nanorc` command line interface parameter).

`N.B.` The configuration performed by `daqconf_multiru_gen` only configures the `HSI` layer of firmware. If the `HSI` firmware shares hardware  with the timing master managed by the global timing partition application then the `IO` hardware layer configuration will be performed at `conf` of that application. If this is not the case, then `IO` hardware layer configuration will need to be performed by the low-level python tools available in the `timing` package. For the rest of the instructions we assume the hardware layer of the `HSI` device is already configured.

Section `Reading only `HSI` hardware example` describes the procedure for generating a configuration allowing the reading out of `HSI` hardware. Section `Reading and configuring HSI hardware` describes the method for creating a configuration allowing the configuring and readout of `HSI` hardware.

`N.B.` The sections below assume you are working with the vertical drift coldbox timing hardware, i.e. `PROD_MASTER_VDC_CH`.

## Reading only `HSI` hardware example
If the `HSI` hardware is controlled independently, the following command will generate a configuration which only reads out the `HSI` hardware, e.g. for the vertical drift coldbox. The reading out of the hardware starts on the command `start`, and stops on `stop`.

`daqconf_multiru_gen --use-hsi-hw --host-hsi np04-srv-030 --hsi-device-name PROD_MASTER_VDC_CH --ttcm-s1 1 mdapp_4proc`

## Configuring `HSI` hardware using the python tools example

To configure the `HSI` hardware using the `timing` python tools, use a `v2.10.0` DUNE DAQ software area to issue the following commands (on the terminal).

`pdtbutler hsi PROD_MASTER_VDC_CH enable reset`

`pdtbutler hsi PROD_MASTER_VDC_CH configure --re-mask 1 --source 1 --rate 1.0`

`pdtbutler hsi PROD_MASTER_VDC_CH start`

`N.B.` If controlling `HSI` hardware, ensure that the global timing partition application is up and in state `configured`. Also ensure that the parameters `--host-global` and `--port-global` match those of the global timing partition application.

`N.B.` The above values of the HSI parameters `--re-mask`, `--source`, `--rate` put the HSI firmware into emulation mode, where `HSIEvent`s are generated (Poisson) at the given rate [in Hz]. For more information, see: https://github.com/DUNE-DAQ/timinglibs/wiki/HSI-python-tool-commands.

Assuming you started the DAQ app configured in `Reading only HSI hardware example`, you should now see `HSIEvent`s flowing.

## Reading and configuring HSI hardware
The following command will generate a configuration which configures and reads out the `HSI` hardware. The reading out of the hardware starts on the command `start`, and stops on `stop`. Configuration is done on `conf`.

`daqconf_multiru_gen --use-hsi-hw --control-hsi-hw --host-hsi np04-srv-030 --hsi-device-name PROD_MASTER_VDC_CH --hsi-source 1 --ttcm-s1 1 --hsi-re-mask 1 --host-global np04-srv-012`

After `boot`, `init`, `conf`, `start`, you should `HSIEvent`s flowing.