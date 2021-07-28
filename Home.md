Welcome to the fw-nrfconnect-nrf wiki!

# Clone Repo
- clone this project
- branch change: `git checkout ase2021`


```
cd /Users/mouradk/gn/ncs
source zephyr/zephyr-env.sh
```

```
cd /Users/mouradk/gn/ncs/mkh_thingy/applications/asset_tracker
west build -b thingy91_nrf9160ns -t menuconfig
west build -b thingy91_nrf9160ns
```


# Download files
* Downlaod bsec_1-4-8-0_generic_release.zip and nrf9160_libsupl-v0.7.0-809cb2e.zip from Gdrive/ASE21/project/libraries
*  `mv bsec_1-4-8-0_generic_release/  nrf/ext` 
*  mkdir /lib/bin/  and `mv supl  /Users/mouradk/gn/ncs/nrf/ext/lib/bin/`

# config
* Asset tracker
  * Cloud
    * [x] MQTT Cloud library
      * [ ] Enable TLS
      * MQTT Cloud server hostname `mqtt.thing.zone`
      * MQTT server port `1883`
      * Amount of entries in the application subscription list `2`
      * [x] Subscribe to get accepted shadow topic, things/<thing-name>/shadow/get/accepted
      * [x] Subscribe to update accepted shadow topic, things/<thing-name>/shadow/update/accepted
      * [x] Enable polling on MQTT socket in MQTT Cloud backend
  * Enable environment sensing in Asset Tracker
    * [x] Use Bosch BME680 BSEC lib
    * Interval in seconds for sending environment data `15`
* Zephyr Kernel
  * Modules
    * nrf/Nordic nRF Connect
      * Networking
        * Application protocols
          * [ ] nRF Cloud library
          * [ ] AWS Jobs library
          * [ ] AWS Jobs FOTA library
      * Libraries
        * [x] nRF91 LTE Link control library
          * SET Band lock mask bit string To  `0000000010000000000000000000`
          * SET PSM setting requested periodic TAU To `00100100`
        * [x] SUPL Client library
  * Sub Systems and OS Services
    * Networking
      * Link layer and IP networking support
        * Network Protocols
          * [x] MQTT Clean Session Flag.
    * Random Number Generators
      * Random generator
        * [x] Use Xoroshiro128+ as PRNG
    *  Static client id --> new_device name 
# Configure New Device

```
cd /Users/mouradk/gn/ncs
source zephyr/zephyr-env.sh
```


```
cd /Users/mouradk/gn/ncs/mkh_thingy/applications/asset_tracker
west build -b thingy91_nrf9160ns -t menuconfig
```

Replace port_number with the group port number (from https://gist.github.com/mkhayati/2d992478cbbed9b1204ddabb1b6ac76c) and the username and the password with the group credentials
* Asset tracker
  * Cloud
    * [x] MQTT Cloud library
      * MQTT server port `port_number`
      *  Enable MQTT Cloud authentication
         * username
         * Password
      *  Static client id --> red-1

# Flash
- downlaod nrfjprog from https://www.nordicsemi.com/Products/Development-tools/nRF-Command-Line-Tools/Download#infotabs

```
west flash --erase
west flash
mosquitto_sub -t 'things/+/shadow/update' -v -h 163.172.151.151 -p 1893 -u red -P p4ssw0rd

```



