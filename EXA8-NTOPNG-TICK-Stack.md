<img src="https://www.cubro.com/wp-content/uploads/Tapping-Aggregation_2-e1575456871946.png" width=300>

# CUBRO EXA8
This project is part of the [Cubro EXA8 Contest](https://www.cubro.com/en/about-us/exa8-contest/)

    The Cubro EXA8 is an affordable and high-performance hardware platform designed with network visibility and monitoring applications foremost in mind. At the heart of the EXA8 is a 4-core ARM CPU paired with 16GB of DDR4 RAM. The front panel of the EXA8 features 8 copper ports, 2 x 1/10G SFP+ ports, as well as a management and console interfaces. 
 
# EXA8 + NTOPNG + InfluxDB
This guide will assist installing NTOPNG and the InfluxDB TICK Stack on the Cubro EXA8

### Challenges
* [x] Adapting, Compiling, Packaging TICK Stack bundle components to arm64/exa8
  * no existing packages for arm64 from influx
* [x] Compiling, Packaging ntopng 4.x as an update to existing components to arm64/exa8
  * no existing packages for arm64 from ntop
* [x] Testing, Optimization and Documentation

<img src="https://camo.githubusercontent.com/58e2a1ecfff62d8ecc9d74633bd1013f26e06cba/687474703a2f2f7777772e6e746f702e6f72672f77702d636f6e74656e742f75706c6f6164732f323031352f30352f6e746f702e706e67" width=150> 
<img src="https://www.influxdata.com/wp-content/uploads/influx-regular-black.jpg" width=200>

## Requirements
Install the QXIP EXA8 Repository for Ubuntu:
```
curl -s https://packagecloud.io/install/repositories/qxip/cubro-pub/script.deb.sh | sudo bash
```

## Influx TICK Stack
### Setup
Install the TICK Stack EXA8 bundle package for arm64:
```
sudo apt-get install tick-exa8
```

### Configuration
* Browse to  `EXA8_IP` port 8888 and configure Chronograf with defaults
  * Click `Add New Connection` _(no changes)_
  * Click `Next` to skip importing Dashboards
  * Click `Continue` to add Kapacitor Connection _(no changes)_
  * Click `Finish`

## NTOP ntopng 
### Setup
Install the latest ntopng 4.x EXA8 package for arm64:
```
apt install ntopng
systemctl restart ntopng
```

* Browse to `EXA8_IP`/ntopng
<img src="https://i.imgur.com/76zcYUu.png" width=600>

### Configuration
* Browse to Settings > Preferences > Timeseries
  * Enable InfluxDB driver
  * Configure URL `http://127.0.0.1:8086`
  * Configure Resolution to `10s` or `1m`
  * Save

<img src="https://i.imgur.com/AqUKXvP.png" width=600>

## Enjoy!
Your EXA8 is now ready to rock with ntopng and the InfluxDB stack
<img src="https://i.imgur.com/VMLgYqM.png" width=600>