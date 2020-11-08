## systemd

in this example you have created a user named `matrix` and you have installed matrix-registration to a virtual environment in a folder called `/home/matrix/matrix-registration/env` with your config file in `/home/matrix/matrix-registration/`

```
###[Unit]
Description=Matrix Registration
After=network.target

[Service]
User=matrix
WorkingDirectory=/home/matrix/matrix-registration/
ExecStart=/home/matrix/matrix-registration/env/bin/matrix-registration --config-path /home/matrix/matrix-registration/config.yaml serve
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
(provided by [@hof:yatrix.org](https://matrix.to/#/@hof:yatrix.org))

### Alternative: systemd/user

a very easy way to have the app running in the background and start on reboot is a systemd/user unit.
in this example your username is `matrix` and you have your `config.yaml` in a folder called `~/matrix-registration/`.

just create a file `~/.config/systemd/user/matrix-registration.service` with:
```python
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