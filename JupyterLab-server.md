To enable autologin, modify:
```bash
/etc/lightdm/lightdm.conf
```

Install service:
```bash
sudo ln -sf `realpath start_jupyterlab` /usr/local/bin/
sudo ln -sf `realpath jupyterlab.service` /etc/systemd/system/
sudo systemctl enable jupyterlab.service
```

View logs:
```bash
sudo journalctl -u jupyterlab.service
```
