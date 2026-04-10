# Your completed cloud-config.yaml file. This should be added to the readme as a code block that has yaml syntax highlighting.
```yaml
#cloud-config
# You will need to edit this file before creating your new servers
users:
  # new user-name, your first name, all lower case
  - name: nathan
    #same as user-name
    primary_group: nathan
    groups: sudo
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    # your public SSH key used to connect to your Droplets
    ssh-authorized-keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFc4Aiyd/E26M39YWfH9M9quaDUuwwlnuhtakHBP1UUY ocean key

write_files:
  - owner: root:root
    path: /etc/caddy/Caddyfile
    content: |
      :80 {
        root * /mnt/share
        file_server browse
      }

package_update: true
package_upgrade: true

packages:
  - ripgrep
  - rsync
  - git 
  - nfs-common
  # add necessary packages to complete the exercise. Git and nfs package.

disable_root: true

runcmd:
  - sed -i -e '/^PermitRootLogin/s/^.*$/PermitRootLogin no/' /etc/ssh/sshd_config
  - systemctl restart ssh
  - useradd -rmd /home/caddy -s /usr/sbin/nologin caddy
  - mkdir -p /mnt/share

```
# Your completed mount file (the ro option file). This should be added to the readme as a code block that has ini syntax highlighting.
```ini
[Unit]
Description=Mount NFS Share /mnt/share
After=network-online.target
Wants=network-online.target

[Mount]
#The NFS Mount Source, look this up in the DigitalOcean web console
What=10.100.0.4:/31593376/db5d32f4-23a3-4ede-994c-6b9fd3440fe7
#The directory on your VM that will connect to the NFS
Where=/mnt/share
Type=nfs
Options=nconnect=8,ro
TimeoutSec=30

[Install]
WantedBy=multi-user.target
```

# A screenshot of the DigitalOcean web console that shows both Droplets were successfully created.
![Screenshot](sh1.png)   

# A screenshot of the DigitalOcean web console that shows that the Network File Storage was successfully created.
![Screenshot](sh2.png)   
# systemctl status screenshots (3 screenshots)
![Screenshot](sh3.png)   
![Screenshot](sh4.png)   

# Screenshot of file server
![Screenshot](sh6.png)   
