# CAKE on WAN

Set up an IFB interface and configure Linux Traffic Control with the CAKE queueing discipline.

## Instalation

Copy files:

```sh
sudo cp cake-on-wan /usr/local/bin/
sudo cp cake-on-wan@.service /etc/systemd/system/
```

## Configuration

Set the upload and download bandwidth limits in the service file (-u and -d on the `ExecStart` line):

```sh
sudoedit /etc/systemd/system/cake-on-wan@.service
sudo systemctl daemon-reload
```

For links with variable bandwidth, such as mobile broadband, consider using [cake-autorate](https://github.com/lynxthecat/cake-autorate) as well.

## Running

Manually:

```sh
sudo cake-on-wan --interface wan1 --download 50mbit --upload 40mbit --verbose
```

As a system service:

```sh
sudo systemctl enable --now cake-on-wan@wan1.service
```

Substitute *wan1* with the name of your WAN interface.
