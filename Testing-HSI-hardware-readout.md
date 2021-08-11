The readout of `HSI` hardware is possible via the configuration generator, `minidaqapp.nanorc.mdapp_multiru_gen`. The readout of `HSI` hardware is enabled via the flag, `--use-hsi-hw`. If this flag is used the following options need to be set correctly.

* --hsi-device-name, Real HSI hardware only: device name of HSI hw
* --hsi-readout-period, Real HSI hardware only: Period between HSI hardware polling [us]
* --ttcm-s1, Timing trigger candidate maker accepted HSI signal ID 1
* --ttcm-s2, Timing trigger candidate maker accepted HSI signal ID 2

`minidaqapp.nanorc.mdapp_multiru_gen` also supports configuring the `HSI` device. This is enabled via the flag, `--control-timing-hw`. If this flag is used in combination with `--use-hsi-hw`, the following parameters along with ones above need to be configured correctly.

* --hsi-endpoint-address, Timing address of HSI endpoint
* --hsi-endpoint-partition, Timing partition of HSI endpoint
* --hsi-re-mask, Rising-edge trigger mask
* --hsi-fe-mask, Falling-edge trigger mask
* --hsi-inv-mask, Invert-edge mask
* --hsi-source, HSI signal source; 0 - hardware, 1 - emulation (trigger timestamp bits)


`N.B.` The configuration performed by `minidaqapp.nanorc.mdapp_multiru_gen` only configures the `HSI` layer of firmware. The `IO` hardware layer configuration cannot currently be performed by `minidaqapp.nanorc.mdapp_multiru_gen`. This is expected to change in the future. For the rest of the instructions we assume the hardware layer of the `HSI` device is already configured.

To use the version `minidaqapp.nanorc.mdapp_multiru_gen` which contains the above capability, set up a software area as described in the section `Setup`. Section `Reading HSI hardware` describes the procedure for generating a configuration allowing the reading out of `HSI` hardware. Section `Reading and configuring HSI hardware` describes the method for creating a configuration allowing the configuring and readout of `HSI` hardware.

## Setup
1. Set up a `v2.8.0` development environment as per step 1 in these [instructions](https://github.com/DUNE-DAQ/minidaqapp/wiki/Instructions-for-setting-up-a-v2.8.0-development-environment).
2. The `timing` package relies on `uhal` `v2.8.1`. In your `dbt-settings`, 

i. replace the line, `"uhal v2_8_0 e19:prof"` with `"uhal v2_8_1 e19:prof"`.

ii. Add `/cvmfs/dunedaq.opensciencegrid.org/products` to your `dune_products_dirs` list

2. Checkout the following feature branches on the two repositories below:

```
minidaqapp - feature/timing_rc_integration
nwqueueadapters - develop
timing - develop
timinglibs - feature/rc_integration
```

3. Run 
```
. dbt-env.sh
dbt-workarea-env
dbt-build.sh
```

4. Install `develop` of `nanorc`, https://github.com/DUNE-DAQ/nanorc.
5. Download a copy of `frames.bin`.

`N.B.` It is expected that some of these steps will simplify with the next nightly.

## Reading HSI hardware
If the `HSI` hardware is controlled independently, the following command will generate a configuration which only reads out the `HSI` hardware. The reading out of the hardware starts on the command `start`, and stops on `stop`.

`python -m minidaqapp.nanorc.mdapp_multiru_gen --use-hsi-hw --host-hsi np04-srv-012 --hsi-device-name BOREAS_FMC_WR_CH --ttcm-s1 8192 mdapp_4proc`

3. Launch `nanorc` with the newly generated configuration.

`nanorc mdapp_4proc`

4. Start the various applications, including the `HSI` readout one, by issuing the commands below.

```
boot 
init
conf
start <run_number>
```

`N.B.` `<run_number>` is your choice of run number.

If all the commands executed correctly, the `HSIReadout` DUNE DAQ module should now be ready to read out `HSIEvents` from the `HSI` hardware.

`N.B.` If your `HSI` hardware is completely offline or unconfigured, you'll see errors from `HSIReadout`.

### `HSI` firmware layer configuration

To configure the `HSI` hardware using the `timing` python tools, use the software area created in `Setup` to issue the following commands (on the terminal).

`pdtbutler hsi BOREAS_FMC_WR_CH enable reset`

`pdtbutler hsi BOREAS_FMC_WR_CH configure --re-mask 8192 -s 1`

If all the commands executed successfully you will now be reading out (emulated) events from the HSI hardware

`N.B.` The above values of the HSI parameters `--re-mask` and `-s` put the HSI firmware into emulation mode, where HSIEvents are generated at a uniform rate. The emulation rate is 62.5e6/(re_mask<<9) Hz.

## Reading and configuring HSI hardware
The following command will generate a configuration which configures and reads out the `HSI` hardware. The reading out of the hardware starts on the command `start`, and stops on `stop`. Configuration is done on `conf`.

`python -m minidaqapp.nanorc.mdapp_multiru_gen --host-timing-hw np04-srv-012 --control-timing-hw --use-hsi-hw --hsi-device-name BOREAS_FMC_WR_CH --hsi-re-mask 8192 --hsi-source 1 --ttcm-s1 8192 mdapp_4proc`

3. Launch `nanorc` with the newly generated configuration.

`nanorc mdapp_4proc`

4. Start the various applications, including the `HSI` readout one, by issuing the commands below.

```
boot 
init
conf
start <run_number>
```

`N.B.` `<run_number>` is your choice of run number.

If all the commands executed successfully you will now be reading out (emulated) events from the HSI hardware.