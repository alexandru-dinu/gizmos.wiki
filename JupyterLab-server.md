All operations require the files in [jupyter/jupyterlab-server](https://github.com/alexandru-dinu/gizmos/tree/master/jupyter/jupyterlab-server).

### enable autologin
```bash
/etc/lightdm/lightdm.conf
```

then [use gnome-keyring without X](https://superuser.com/questions/141036/use-of-gnome-keyring-daemon-without-x) by adding these lines to `/etc/pam.d/login`:
```
auth     optional  pam_gnome_keyring.so
session  optional  pam_gnome_keyring.so auto_start

```

### install service
```bash
sudo ln -sf `realpath start_jupyterlab` /usr/local/bin/
sudo ln -sf `realpath jupyterlab.service` /etc/systemd/system/
sudo systemctl enable jupyterlab.service
```

### view logs
```bash
sudo journalctl -u jupyterlab.service
```
