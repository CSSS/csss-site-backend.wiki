In order to setup the website on a new VM / Droplet, you can simply use the `fresh_setup.sh` script. 

However, there are a few manual configurations you must do:
1. Setup [the firewall](https://cloud.digitalocean.com/networking/firewalls) to only allow incoming traffic through the following ports: `22` (ssh), `80` (http), and `443` (https).