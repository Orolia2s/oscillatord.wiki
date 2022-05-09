This page contains tips regarding build and install of the whole software stack around the ART card.

# Introduction

ART Card software stack contains the following projects:

- **Time Appliance Project**: contains the driver. [Github](https://github.com/opencomputeproject/Time-Appliance-Project)
- **Ubloxcfg**: Library to communicate with the GNSS receiver through serial. [Github](https://github.com/phkehl/ubloxcfg)
- **Disciplining-minipod**: Disciplining algorithm library. [Github](https://github.com/Orolia2s/disciplining-minipod)
- **Oscillatord**: Daemon handling gathering of input data, call to disciplining algorithm and apply of output decision. [Github](https://github.com/Orolia2s/oscillatord)


Metaphorically, Disciplining-minipod is the **brain** of the solution, Oscillatord is the **body** that collect stimuli and act.

# Build and install tips

When program does not compile or work, always start by checking dependencies:

- Make sure driver has been compiled on the last commit tested and si loaded in the kernel
  - To rebuild driver in Time-Appliance-Project/Time-Card/DRV:
```
sudo bash ./remake
sudo rmmod ptp_ocp
sudo modprobe mtd
sudo insmod ptp_ocp.ko
```
check in sudo dmesg that driver correctly detects the card and create the different devices

```
ls /sys/class/timecard/ocpX to list all sysfs of the card
```
- Make sure ubloxcfg is compiled and installed as a library on the last tested commit:
  - In ubloxcfg:
```
make libubloxcfg.so
sudo make install-library
```
- Make sure disciplining-minipod is installed on the branch you want it to be installed
  - In disciplining-minipod
```
mkdir build
cd build
cmake ..
make
sudo make install
```
- Make sure oscillatord is installed on the branch you want it to be installed
 - in oscillatord
```
mkdir build
cd build
cmake -DBUILD_TESTS=true -DBUILD_UTILS=true ..
make
sudo make install
```
 - Make sure /etc/oscillatord.conf or /etc/oscillatord_<NAME>.conf is up to date and has all the config variables defined in oscillatord/example_configurations/oscillatord_default.conf
- Restart oscillatord service:
```
sudo systemctl restart oscillatord.conf
```
or
```
sudo systemctl restart oscillatord_<NAME>.conf
```