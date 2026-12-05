# Post-installation validation

## Observed evidence
- Installation completion screen and successful desktop login.
- `pwd` returned `/home/itadmin`.
- `lsb_release -a` returned Ubuntu 24.04.5 LTS, release 24.04, codename noble.
- APT upgrade confirmation prompt was displayed; completion was not captured.

## Recommended next checks (not yet verified)
Run the following commands individually and capture the output:

```bash
hostnamectl
lsb_release -a
free -h
lscpu
lsblk -f
df -h
ip -br address
ip route
getent hosts ubuntu.com
sudo apt update
sudo apt upgrade
systemctl status open-vm-tools --no-pager
systemctl --failed
```

Review the upgrade prompt before accepting. Record actual results and any errors. If guest tools are missing, document their installation separately. Redact personal paths, secrets and sensitive network information before publishing.
