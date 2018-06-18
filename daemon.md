## systemd
### systemd/user

a very easy way to have the app running in the background and start on reboot is a systemd/user unit.
in this example your username is `matrix` and you installed the app from git to `~/matrix-registration/`.

just create a file `~/.config/systemd/user/matrix-registration.service` with:
```python
[Unit]
Description=Matrix Registration

[Service]
WorkingDirectory=/home/matrix/matrix-registration/
Type=simple
ExecStart=/home/matrix/matrix-registration/bin/python -m matrix_registration api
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