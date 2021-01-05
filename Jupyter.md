# JupyterLab server

All operations require the files from [jupyter/jupyterlab-server](https://github.com/alexandru-dinu/gizmos/tree/master/jupyter/jupyterlab-server).

## Server config
In `~/.jupyter/jupyter_server_config.py`:
```python
c.ServerApp.certfile = 'cert.pem'
c.ServerApp.keyfile = 'cert.pem'
c.ServerApp.ip = '*'
c.ServerApp.password = '<sha1>'
c.ServerApp.open_browser = False
c.ServerApp.port = <port>
```

## Enable autologin
Add the following lines to `/etc/lightdm/lightdm.conf`:
```bash
autologin-enable=true
autologin-guest=false
autologin-user=<user> # change to your user
autologin-user-timeout=0
allow-guest=false
```

To disable autologin, comment the lines.

## Install service
```bash
sudo ln -sf `realpath start_jupyterlab` /usr/local/bin/
sudo ln -sf `realpath jupyterlab.service` /etc/systemd/system/
sudo systemctl enable jupyterlab.service
```

also enable `sshd`:
```bash
sudo systemctl enable sshd
```

## View logs
```bash
journalctl -fu jupyterlab.service
```

## Be careful with
- `nb_conda` and `nb_conda_kernels` python packages
  - they _mess_ with some default kernels in `~/anaconda3/etc/jupyter` (`jupyter_config.json` and `jupyter_notebook_config.json`)

# Resources

- [git-jupyter](https://mg.readthedocs.io/git-jupyter.html)
