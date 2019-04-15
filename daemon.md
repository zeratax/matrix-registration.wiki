## systemd
### systemd/user

a very easy way to have the app running in the background and start on reboot is a systemd/user unit.
in this example your username is `matrix` and you have your `config.yaml` in a folder called `~/matrix-registration/`.

just create a file `~/.config/systemd/user/matrix-registration.service` with:
```python
[Unit]
Description=Matrix Registration

[Service]
WorkingDirectory=/home/matrix/matrix-registration/
Type=simple
ExecStart=/usr/bin/python3.6 -m matrix_registration api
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