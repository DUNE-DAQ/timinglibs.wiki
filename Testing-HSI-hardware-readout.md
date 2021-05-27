In order to test the reading of `HSIEvents` from real `HSI` hardware, two different software entities are needed: `control` and `readout`.  The instructions below describe to how to set up and run them.

## Readout

1. Set up a `minidaqapp` environment as per these [instructions](https://github.com/DUNE-DAQ/minidaqapp/wiki/Instructions-for-setting-up-a-v2.6.0-development-environment). Follow steps 1-6, using the branch `feature/hsi_hw_readout` for `minidaqapp`.  [Note from Kurt on 26-May at 21:05 Chicago time: I believe that we also need to use commit hash `ae5e2623` in the _readout_ repo and tag `v1.0.2` in the _trigger_ repo.]
2. Run the command below to generate a configuration aimed at reading the HSI hardware present at NP04. 

`python -m minidaqapp.nanorc.mdapp_multiru_gen --host-ru localhost -d ./frames.bin -o . -s 100 --host-hsi np04-srv-012 --hsi-device-name BOREAS_TLU --ttcm-s1 64 mdapp_hsi_hw`.

`N.B.` The `HSI` readout app needs to run on `np04-srv-12`.

3. Launch `nanorc` with the newly generated configuration.

`./nanorc/nanorc.py mdapp_hsi_hw`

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

## Control
In order to control and configure the `HSI` hardware, you'll need to configure the `timing master` so that it starts producing a valid timing datastream. You'll also need to configure the `HSI` endpoint so that it locks onto the incoming timing datastream, and then enable the `HSI` functionality. The steps for these tasks are below.

0. To run these steps, you can reuse DUNE DAQ environment set up in the previous section. However, the `timing app` needs to be run from `np04-srv-012`. 
1. To generate a sample configuration for controlling the `timing master` and `HSI` at NP04, run the following command:

`python -m timinglibs.timing_app_confgen --master-device-name BOREAS_TLU --hsi-device-name BOREAS_TLU --hsi-re-mask 64 --hsi-source 1`.

`N.B.` In the configuration at NP04 at the moment, the `timing master` and the `HSI` endpoint are physically located in the same hardware device.

`N.B.` The above values of the `HSI` parameters `--hsi-re-mask` and `--hsi-source` put the `HSI` hardware endpoint into `emulation` mode, where HSIEvents are generated at a uniform rate. The emulation rate is 62.5e6/(re_mask<<9) Hz.

2. Start a `daq_application` with the generated configuration using the command:

`daq_application --name timing_app -c stdin://timing_app.json`

3. Issue the following commands to set up the application, along with the `timing master` and `HSI`.

```
init
conf
start
master_io_reset
master_set_timestamp
partition_configure
partition_enable
hsi_reset
hsi_endpoint_enable
hsi_configure
hsi_start
```

If all the commands executed successfully you will now be reading out events from the HSI hardware