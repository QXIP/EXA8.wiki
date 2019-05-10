# EXA8

## Remote SSH Access
#### NGROK
##### Setup
```
wget https://bin.equinox.io/a/nmkK3DkqZEB/ngrok-2.2.8-linux-arm64.zip
unzip ngrok-2.2.8-linux-arm64.zip
chmod +x ngrok
````
##### Usage
```
./ngrok tcp 22
```

#### SERVEO
##### Server
```
ssh -R exa8qxip:22:localhost:22 serveo.net
```
##### Client
```
ssh -J serveo.net root@exa8qxip
```

