# Setting up Vdemo

* Install
  * xterm
  * tcl, tclx, tcllib, tk
  * screen

* Download itk and iwidgets from http://sourceforge.net/projects/kbskit/files/itk/
  * Unzip
  * In unzipped itk directory
    * `sudo cp -r library /usr/lib/tcllib/itk4.0b1`
  * In unzipped iwidgets directory
    * `sudo cp -r library /usr/lib/tcllib/iwidgets4.1`

* Use the preset [[sshd_config Preset]] for your `/etc/ssh/sshd_config`
  * Replace `<PUT_USERNAME_HERE>` with your local username

* `sudo ssh-keygen -A`

* `ssh-keygen`
  * use empty passphrases

* `sudo systemctl restart sshd`

* `ssh-copy-id localhost`

* Edit your `~/.config/rsb.conf` as follows:
```
[transport.spread]
host    = localhost
port    = 4803
enabled = 1
```
