## systemd

in this example you have created a user named `matrix-registration` and you have installed matrix-registration to a virtual environment in a folder called `/opt/matrix-registration`

```ini
###[Unit]

[Unit]
Description=Matrix-registration daemon
After=matrix-synapse.service
BindsTo=matrix-synapse.service

[Service]
Type=simple
User=matrix-registration
WorkingDirectory=/opt/matrix-registration
ExecStart=/opt/matrix-registration/bin/python bin/matrix-registration serve
Restart=always

[Install]
WantedBy=multi-user.target
```
(provided by [@olmari:hacklab.fi](https://matrix.to/#/@olmari:hacklab.fi))

Now just enable and start the unit with:
```bash
$ systemctl enable matrix-registration
$ systemctl start matrix-registration
```

### Alternative: systemd/user

a very easy way to have the app running in the background and start on reboot is a systemd/user unit.
in this example your username is `matrix` and you have your `config.yaml` in a folder called `~/matrix-registration/`.

just create a file `~/.config/systemd/user/matrix-registration.service` with:
```ini
[Unit]
Description=Matrix Registration

[Service]
WorkingDirectory=/home/matrix/matrix-registration/
Type=simple
ExecStart=matrix-registration serve
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

Now just enable and start the unit with:
```bash
systemctl --user enable matrix-registration
systemctl --user start matrix-registration
```

To make sure the systemd file starts right after boot execute this:
```
# loginctl enable-linger username
```
See https://wiki.archlinux.org/index.php/Systemd/User#Automatic_start-up_of_systemd_user_instances for more information