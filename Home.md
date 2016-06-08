# How to run everything.

* install `Raspbian`, download here: https://www.raspberrypi.org/downloads/raspbian/
* and put on SD card, yes
* run `sudo apt-get update` first - as always
* run `sudo apt-get upgrade`
* clone the git repository
* install requirements with `pip install requirements.txt`

Run the following before running the program:
* `sudo mkdir /var/tmp`
* `echo "tmpfs /var/tmp tmpfs nodev,nosuid,size=250M 0 0" | sudo tee --append /etc/fstab`
* `sudo mount -a`


## Some problems with pygame

* `requirements_old.txt` are installed with `apt-get` and `requirements.txt` via `pip`