# Ansible LAMP stack

## Pre-install
- Ansible connects as `ansible_user` (default `martin`, SSH key) and uses passwordless sudo (`ansible_become=true`) in `hosts.ini`
- on a fresh server where only root exists yet, set `ansible_user=root` for the first (bootstrap) run
- set `ansible_ssh_pass` in `hosts.ini` only if you don't have SSH key authentication (`sshpass` is required as well)

## Installation
- install ansible
- edit `hosts.ini`
- run `./run_playbooks`

## Post-install
- run `sudo service apache2 stop`
- run `sudo certbot certonly` and configure https in `/etc/apache2/sites-available/vhosts.conf`
- run `sudo service apache2 start`
- run `sudo mysql_secure_installation` and set a new root password
- run `sudo mysql -uroot -p` and run `update mysql.user set plugin = 'mysql_native_password' where User='root';` and `FLUSH PRIVILEGES;` so any user can log into mysql
- add swap (https://linuxize.com/post/how-to-add-swap-space-on-debian-9/) (TODO automate with geerlingguy.swap)
