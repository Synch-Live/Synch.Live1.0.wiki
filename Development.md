# Workflow
Development for SL can happen in two ways. Either _on the metal_, using the hardware, or in a _local_ environment. When working on local environments, we prefer to work on branches and only merge with main after the changes are successfully tested live. Depending on the workflow chosen, the development-testing-deployment loop recommended is:

## Local dev
1. branch 
2. implement feature
3. test feature locally
4. deploy feature to live system via Ansible
5. test feature live
6. create pull request, and after code review, merge branch into main.

## Live dev
1. branch
2. implement feature directly on the live system
3. test feature live
4. create pull request, and after code review, merge branch into main.

> **Note**: there is currently no CI/CD in place.

The instructions for setting up development environments are below.

# Setup

## Local environment

### Observer

First, make sure you have studied the [`README.md`](https://github.com/Synch-Live/Synch.Live1.0/tree/main/python/camera) in `python/camera`. Some of the content in that document, in particular **Running the code for development**, contains examples of all the different ways to use the SL observer code locally.

> **Note**: some sections of the `README.md` should be ported to this page. 



1. Make sure you have Python 3.7+ installed and a virtualisation solution (`venv`, `pyenv`, `pipenv` etc).

2. Clone the repository
   ```zsh
   git clone git@github.com:Synch-Live/Synch.Live1.0.git
   ```

3. Install the Python requirements in an environment, e.g. in `pipenv`, and enter that environment. The [`requirements.txt`](https://github.com/Synch-Live/Synch.Live1.0/blob/main/python/camera/requirements.txt) is in `python/camera` and lists all the necessary packages. 
   ```zsh
   cd Synch.Live1.0/python/camera
   pipenv install -r requirements.txt
   pipenv shell
   ```
4. Install the `camera` Python package from the root `python` folder
   ```zsh
   cd ..
   pip install -e .
   ```
   > **Note**: this project could be turned into an official Pip package available on PyPi.

5. To run a local server mocking the PiCamera, you can use some video footage from `media/video/`, or your webcam. 

   > **Note**: the webcam has only been tested on Linux.

6. Create a config for local dev, or use an [existing one](https://c.com/Synch-Live/Synch.Live1.0/blob/main/python/camera/config/generic-camera.yml). To use webcam, set `CAMERA: 0` and to use a video set `CAMERA: ../media/video/1.avi`. If you're using webcam, you may want to change `TASK: emergence` to `TASK: ''` in the config, as the system misbehaves when it's asked to compute emergence on video that does not look as expected.  

7. Enable the config via environment variable, and run the server
   <br/>
   * Instructions for <u>Linux/Mac</u> users:

     ```zsh
     CONFIG_PATH='./camera/config/default.yml' python3 camera/server/server.py local
     ```
     or 
   
     ```zsh
     export CONFIG_PATH='./camera/config/default.yml'
     python3 camera/server/server.py local
     ```
   * Instructions for <u>Windows</u> users:
     <br/>
     Use a PowerShell Terminal to add CONFIG_PATH to the Environment Variables. Remember to replace [FULL PATH]!
     ```zsh
     [Environment]::SetEnvironmentVariable("CONFIG_PATH", "[FULL PATH]\camera\config\default.yml", "User")
     ```
     Restart the PowerShell terminal. Check that CONFIG_PATH has been added correctly:
     ```zsh
     Get-ChildItem Env:
     ```

     Run the server:
     ```zsh
     python camera/server/server.py local
     ```

8. Visit page at `localhost:8888` and <u>Start tracking</u>.

> **Note**: the above instructions normally work very well on Linux and Mac. We have not had a chance yet to develop via Windows, so if you use Windows please let me know if you have any troubles, and we will find a solution. If you have figured out your own workflow please do not hesitate to update this page.

### Player hat

The local environment for the hats is useful for refactoring and adding new features such as blinking patterns and timings. The abstract class `Headset` in [`headset.py`](https://github.com/Synch-Live/Synch.Live1.0/blob/main/python/leds/headset.py) allows mocking a headset object and will print colour changes to logs, so it can be used as a testing ground before adding various features to the hat. 

> **Note**: as one of the projects consists in creating a webserver on the hat, the local environment will become more and more useful to mock said web server and test that the headset responds to commands issued from webserver.  

> **Note**: Skip steps 1 and 2 if you have followed the above tutorial for the Observer.

1. Make sure you have Python 3.7+ installed and a virtualisation solution (`venv`, `pyenv`, `pipenv` etc).

2. Clone the repository (if not done previously)
   ```zsh
   git clone git@github.com:Synch-Live/Synch.Live1.0.git
   ```

3. Install the Python requirements in an environment, e.g. in `pipenv`, and enter that environment. The [`requirements.txt`](https://github.com/Synch-Live/Synch.Live1.0/blob/main/python/camera/requirements.txt) is in `python/camera` and lists all the necessary packages. 
   ```zsh
   cd Synch.Live1.0/python/leds
   pipenv install -r requirements.txt
   pipenv shell
   ```
   > **Note**: this project could be turned into an official Pip package available on PyPi.

4. In production, `experiment.py` is run every time an experiment starts. Alternatively, [`mockloop.py`](https://github.com/Synch-Live/Synch.Live1.0/blob/main/python/leds/mockloop.py) contains an example of using the `Headset` abstract class to mock player hat behaviour.



## Live environment
The live experimental environment consists of an observer and at least two players connected to the same network. At the moment another machine is required to deploy software, run commands via Ansible, or SSH into the observer.

### Network

1. Setup router
    - Make sure the router is turned on and well configured. 
    - The router configuration page is at `http://192.168.100.1`, can be accessed in browser.
    - The system expects the following configuration for Wireless/WLAN, which you can set in Networks > LAN

        Router IP:   `192.168.100.1`
        Gateway:     `192.168.100.1/24`
        Subnet mask: `255.255.255.0`
         
    - The system works fine without an internet connection, unless you want to synchronise clocks or install packages. In which case it is recommended you chain the router via ethernet to your home router. This is not possible in most institutional networks, as only a device with a permitted MAC address can connect via LAN to the said network. If you have the means to apply to have it permitted in your college, then go ahead!

2. IP address
    - When you connect your laptop or PC to the Synch.Live network for development, you should, hopefully, be assigned an IP that is NOT in the range 100-199 as this is allocated to the system. Since not all routers have DHCP and DNS servers, I recommend you try to set a static IP for your machine when it is connected to that network, e.g. `192.168.100.99`.
    
3. Hosts
    - make sure the [hosts]() file used by Synch.Live is included in your hosts e.g. on Linux and Mac is `/etc/hosts`. With this you'll be able to e.g. ping the desired component without having to type its IP
   ```zsh
   ping observer
   ```

### Observer

1. Make sure that the ribbon cable is in place, and that the ball mount and the screw are tightly set together.
2. Power on the observer with a USB-C cable. Best to use a high quality charging cable like the ones that support Fast Charge on mobiles. The observer turns on automatically as soon as it is connected to power.
3. SSH into observer
   ```
   ssh pi@observer
   ```
4. Install the `camera` Python package from the home folder (this should only be done when the codebase changes, but is not required for every run)
   ```
   cd ~
   pip install -e .
   ```
5. Start server with default config, or set `CONFIG_PATH` environment variable if another config is desired.
   ```
   python3 camera/server/server.py local
   ```
6. Visit page at `localhost:8888` and <u>Start tracking</u>.

7. To calibrate zoom and focus one needs to manually turn the wheels on the [varifocal lens](https://thepihut.com/collections/raspberry-pi-camera-lenses/products/c-mount-lens-for-raspberry-pi-hq-camera-2-8-12mm-varifocal). 
- Calibrate zoom by rotating the wheel farthest from the lens mount.
- Calibrate focus by rotating the wheel closest to the lens mount.

8. Calibrate camera settings such as exposure time, white balance, and ISO from the Web UI.


### Player
1. Make sure battery is charged, and plug the Pi in the battery via USB. You may need to turn on the battery and the hat will boot. At the time of writing, at least the pilot light should turn on at boot.
2. SSH into player
   ```
   ssh pi@player5
   ```
3. Test lights, by running `wait.py` on the hat and choosing one of `pilot`, `rainbow`, `breathe`, or `exposure`. To stop it and turn off lights you need to interrupt and run `stop.py` afterwards.
   ```
   python3 leds/wait.py rainbow
   python3 leds/stop.py
   ```

4. Test timings. To check that two hats are synchronised enough, one could run `mockloop.py` at the same time on both hats, either manually or via Ansible (set `MINUTE` to the time the blinking should start). See also the Ansible [`README.md`](https://c.com/Synch-Live/Synch.Live1.0/blob/main/python/camera/config/generic-camera.yml).
   ```zsh
   python3 leds/mockloop.py
   ```
   ```zsh
   ansible-playbook sync_time.yml -t experiment -f 10
   ansible-playbook test_lights.yml -t schedule -f 10 --extra-vars MINUTE=30
   ```


### SSH config (Linux)
Now that everything is up and running, a few words about SSH. All devices have username `pi` and the same password. It is recommended to use SSH keys rather than typing the password in, and it would be best if each developer has an SSH key specifically for SL and nothing else. The keys can be generated by 
```zsh
ssh-keygen -t ed25519 -b 256 -f ~/.ssh/synchlive
```
and then add it to the relevant hosts by (e.g., for `observer`)
```zsh
cat ~/.ssh/synchlive.pub | ssh pi@observer "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```
Finally, to be able to use the right key and username for each host, you could add the following to your SSH config (~/.ssh/config) for each host (replace `observer` with e.g. `player10`)
```config
Host observer
  HostName observer
  User pi
  IdentityFile /home/m/.ssh/ansible
  IdentitiesOnly yes
```


### SSH config (Windows)
Now that everything is up and running, a few words about SSH. All devices have username `pi` and the same password. It is recommended to use SSH keys rather than typing the password in, and it would be best if each developer has an SSH key specifically for SL and nothing else. The keys can be generated in terminal by 
```zsh
ssh-keygen
```
Press Enter to leave the subsquent options at defaults. A passphrase is optional but is more secure. Make sure you remember your passphrase as it will be needed each time a connection is made! 
The private and public keys are stored in the following folder: C:\User[YourUserName].ssh

Add your public key, stored in the .pub file, to the relevant hosts by (e.g., for `observer`) ssh-ing into the host, e.g. the observer and using the following commands:
```zsh
ls -a
cd .ssh
vim authorized_keys
```
To login using Putty, carry out the following instructions:
1. Connect to the Synch.Live WiFi network.
2. Open Putty and put the host name in the "Host Name (or IP address" field.
3. Under the "Data" tab, enter pi as the username.
4. Under the "SSH" tab, and then the "Auth" tab, browse for your SSH key. Instructions for converting your existing private key to a Putty private key (.ppk) are [here](https://www.simplified.guide/putty/convert-ssh-key-to-ppk)
5. If the instructions for the SSH key don't work, use the password to login as provided by your supervisor contact.

### File transfer/editing via WinSCP (Windows)
In order to access the Hats via WinSCP, do the following:
1. Open WinSCP.
2. Enter the "Host name" as the hat name, e.g. "player 4". Enter the "Port number" as 22. Enter the "User name" as pi.
3. Enter the password, as provided by your supervisor.
4. Click "Advanced".
5. Under the "Connection" tab, go to "Tunnel".
6. Enter the "Host name" as "synchlive.ddns.net". Enter the "Port number" as 1984. Enter the "User name" as pi. For the "Private key file" field, find your .ppk file which provides your private key as a Putty private key.
7. Click "OK" at the bottom of the window.
8. Click "Save". Make sure the "Save password" checkbox is ticked on the popup that appears. Then click "OK".
9. From now on, you can just click on the hat name on the left-hand pane, and click "login" to view, edit and transfer files on the hat.

In order to access the Observer via WinSCP, do the following:
1. Open WinSCP.
2. Enter the "Host name" as the observer. Enter the "Port number" as 22. Enter the "User name" as pi. Enter the "Password" as provided by your supervisor. This should be the same password as from Step 3 above.
3. Click "Save". Make sure the "Save password" checkbox is ticked on the popup that appears. Then click "OK".
4. From now on, you can just click on "observer" on the left-hand pane, and click "login" to view, edit and transfer files on the observer.
