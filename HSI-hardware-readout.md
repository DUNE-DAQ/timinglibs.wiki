The readout of `HSI` hardware is possible via the configuration generator, `minidaqapp.nanorc.mdapp_multiru_gen`. The readout of `HSI` hardware is enabled via the flag, `--use-hsi-hw`. If this flag is used the following options need to be set correctly.

* `--timing-hw-connections-file`, Connections file containing the HSI device entry
* `--hsi-device-name`, Real HSI hardware only: device name of HSI hw
* `--hsi-readout-period`, Real HSI hardware only: Period between HSI hardware polling [us]
* `--ttcm-s1`, Timing trigger candidate maker accepted HSI signal ID 1
* `--ttcm-s2`, Timing trigger candidate maker accepted HSI signal ID 2

`minidaqapp.nanorc.mdapp_multiru_gen` also supports configuring the `HSI` device. This is enabled via the flag, `--control-timing-hw`. If this flag is used in combination with `--use-hsi-hw`, the following parameters along with ones above need to be configured correctly.

* `--host-timing-hw`, Host on which the timing hardware control module will run
* `--hsi-endpoint-address`, Timing address of HSI endpoint
* `--hsi-endpoint-partition`, Timing partition of HSI endpoint
* `--hsi-re-mask`, Rising-edge trigger mask
* `--hsi-fe-mask`, Falling-edge trigger mask
* `--hsi-inv-mask`, Invert-edge mask
* `--hsi-source`, HSI signal source; 0 - hardware, 1 - emulation (bits 31-1: trigger timestamp bits, bit 0: periodic randoms)

`N.B.` If the `HSI` hardware has been configured to be in `emulation` mode, the rate at which bit 0 of the `HSI` signal map is asserted is set by the `minidaqapp.nanorc.mdapp_multiru_gen` parameter, `trigger-rate-hz`. This parameter is used to calculate another parameter, `trigger-interval-ticks`, which is actually the parameter used to set the rate of `HSI` bit 0. This configuration is applied at the commands, `conf`, `start`, and `resume`, where the parameter can be overwritten with commands `start` and `resume` (via a `nanorc` command line interface parameter).

`N.B.` The configuration performed by `minidaqapp.nanorc.mdapp_multiru_gen` only configures the `HSI` layer of firmware. The `IO` hardware layer configuration cannot currently be performed by `minidaqapp.nanorc.mdapp_multiru_gen`. This is expected to change in the future. For the rest of the instructions we assume the hardware layer of the `HSI` device is already configured.

Section `Reading only `HSI` hardware example` describes the procedure for generating a configuration allowing the reading out of `HSI` hardware. Section `Reading and configuring HSI hardware` describes the method for creating a configuration allowing the configuring and readout of `HSI` hardware.

`N.B.` The sections below assume you are working with the vertical drift coldbox timing hardware, i.e. `PROD_MASTER_VDC`.

## Reading only `HSI` hardware example
If the `HSI` hardware is controlled independently, the following command will generate a configuration which only reads out the `HSI` hardware, e.g. for the vertical drift coldbox. The reading out of the hardware starts on the command `start`, and stops on `stop`.

`python -m minidaqapp.nanorc.mdapp_multiru_gen --use-hsi-hw --host-hsi np04-srv-012 --hsi-device-name PROD_MASTER_VDC --ttcm-s1 1 mdapp_4proc`

## Configuring `HSI` hardware using the python tools example

To configure the `HSI` hardware using the `timing` python tools, use a `v2.8.1` DUNE DAQ software area to issue the following commands (on the terminal).

`pdtbutler hsi PROD_MASTER_VDC enable reset`

`pdtbutler hsi PROD_MASTER_VDC configure --re-mask 1 --source 1 --rate 1.0`

`pdtbutler hsi PROD_MASTER_VDC start`

`N.B.` The above values of the HSI parameters `--re-mask`, `--source`, `--rate` put the HSI firmware into emulation mode, where `HSIEvent`s are generated (Poisson) at the given rate [in Hz]. For more information, see: https://github.com/DUNE-DAQ/timinglibs/wiki/HSI-python-tool-commands.

Assuming you started the DAQ app configured in `Reading only HSI hardware example`, you should now see `HSIEvent`s flowing.

## Reading and configuring HSI hardware
The following command will generate a configuration which configures and reads out the `HSI` hardware. The reading out of the hardware starts on the command `start`, and stops on `stop`. Configuration is done on `conf`.

`python -m minidaqapp.nanorc.mdapp_multiru_gen --control-timing-hw --host-timing-hw np04-srv-012.cern.ch --use-hsi-hw --host-hsi np04-srv-012.cern.ch --hsi-device-name PROD_MASTER_VDC --hsi-source 1  --hsi-re-mask 1 --trigger-rate-hz 1. --ttcm-s1 1 mdapp_4proc`

After `boot`, `init`, `conf`, `start`, you should `HSIEvent`s flowing.