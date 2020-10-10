All operations require the files from [jupyter/jupyterlab-server](https://github.com/alexandru-dinu/gizmos/tree/master/jupyter/jupyterlab-server).

## Enable autologin
```bash
/etc/lightdm/lightdm.conf
```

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
