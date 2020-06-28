<img src="https://www.cubro.com/wp-content/uploads/Tapping-Aggregation_2-e1575456871946.png" width=300>

# CUBRO EXA8

This project is part of the Open-Source [Cubro EXA8 Contest](https://www.cubro.com/en/about-us/exa8-contest/)

Authors: [kYroL01](https://github.com/kYroL01), [lmangani](https://github.com/lmangani)

# EXA8 + NTOPNG + InfluxDB
This guide will assist installing NTOPNG and the InfluxDB TICK Stack on the Cubro EXA8

### Challenges
* [x] Adapting, Compiling, Packaging TICK Stack bundle components to arm64/exa8
  * no existing packages for arm64 from influx
* [x] Compiling, Packaging ntopng 4.x as an update to existing components to arm64/exa8
  * no existing packages for arm64 from ntop
* [x] Testing, Optimization and Documentation

## Requirements
Install the QXIP EXA8 Repository for Ubuntu:
```
curl -s https://packagecloud.io/install/repositories/qxip/cubro-pub/script.deb.sh | sudo bash
```

## Influx TICK Stack
<img src="https://www.influxdata.com/wp-content/uploads/influx-regular-black.jpg" width=200>

### Setup
Install the TICK Stack EXA8 bundle package for arm64:
```bash
sudo apt-get install tick-exa8
```

### Start the services
```bash
sudo systemctl start influxdb
sudo systemctl start kapacitor
sudo systemctl start chronograf
```

### Configuration
* Browse to  `EXA8_IP` port 8888 and configure Chronograf with defaults
* Click `Add New Connection` _(no changes)_
* Click `Next` to skip importing Dashboards
* Click `Continue` to add Kapacitor Connection _(no changes)_
* Click `Finish`

## NTOP ntopng 

<img src="https://camo.githubusercontent.com/58e2a1ecfff62d8ecc9d74633bd1013f26e06cba/687474703a2f2f7777772e6e746f702e6f72672f77702d636f6e74656e742f75706c6f6164732f323031352f30352f6e746f702e706e67" width=150> 

### Setup
Install the latest ntopng 4.x EXA8 package for arm64:
```bash
apt install ntopng
systemctl restart ntopng
```

* Browse to `EXA8_IP`/ntopng

<img src="https://i.imgur.com/76zcYUu.png" width=700>

### Configuration
* Browse to Settings > Preferences > Timeseries
* Enable InfluxDB driver
* Configure URL `http://127.0.0.1:8086`
* Configure Resolution to `10s` or `1m`
* Save the configuration

<img src="https://i.imgur.com/AqUKXvP.png" width=700>

## Enjoy!!!
Your EXA8 is now ready to rock with ntopng and the InfluxDB stack

<img src="https://i.imgur.com/VMLgYqM.png" width=700>

### Installing Grafana
If you prefer using Grafana instead of Chronograf, follow the next steps:
```
sudo apt-get install -y adduser libfontconfig1
wget https://dl.grafana.com/oss/release/grafana_7.0.4_arm64.deb
sudo dpkg -i grafana_7.0.4_arm64.deb
```

Configure the Grafana port in `/etc/grafana/grafana.ini`
```
# The http port  to use
http_port = 3333
```

Apply the changes and start the service:
```
systemctl daemon-reload
systemctl enable grafana-server
systemctl start grafana-server
```
<img src="https://grafana.com/static/img/grafana/redesign-dashboard_home.png" width=700>