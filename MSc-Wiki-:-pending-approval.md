# Synch.Live

Synch.Live can be run in two modes: *live experiment* mode or *development* mode. This page gives a high level overview of how to work in the ecosystem. More detailed information can be found in the `README.txt` files within the relevant folders.

### Some important terminology:
- Observer: This is a camera mounted on a Raspberry Pi. 
- Hats: These are hats that have LEDs, a Pi, and a battery mounted on them.
- Router: This is a dedicated router that is required for connecting to any of the hardware devices.

# Live experiment mode
You can run the Synch.Live experiment without installing anything on your laptop. You need different bits of kit depending on whether you want to run the **full experiment**, or just play with the **hats**.


This section assumes that the system is already set-up with the latest Observer and hat code. For more detail on setting up the system, see [here](https://github.com/Synch-Live/Synch.Live1.0/tree/observer_pi) for the Observer and [here](https://github.com/Synch-Live/Synch.Live1.0/tree/hats) for the hats.

### Full experiment
1. Switch on all of the hardware devices: Observer, Hats, and Router. Give them a minute or two to boot.
2. Connect to the router from your laptop.
3. Navigate to `observer.local:5000/` in your browser. This will take you to the Home page of the Observer app. From here, you can navigate to the any of the connected Hats. If this doesn't work, try `http://192.168.100.100:5000/`. If you want to connect directly to the hats rather than going through the Observer home page, then go to `player4:local.:5000/` or `player5:local.:5000/`. Note that navigation from the Observer to the Hats via automatic hat detection currently does not work well for Windows users. Unix/Linux should be fine.
4. Once you navigate to one hat, you can move between other hats using the navigation bar at the top of the webpage. You can navigate back to the Observer by returning to the Home page.
5. See the Observer and Hats pages for details on each app's features. 

### Hats only
If you just want to play with the hats and not the Observer, then simply follow the steps above but do not turn on the Observer. The last 3 digits of the IP address correspond to the number of the hat that you have, which is shown on the hat itself. For example, if you have Hat 5, then go to http://192.168.100.105:5000/.

# Development mode
The Synch.Live system is made up of two linked apps: one for the Observer, and one for the Hats. The apps are linked by URLs in the Home page of each app. You can work on the Observer or Hat apps without being connected to the hardware. You cannot easily mock the fully connected Observer + Hat system in develompent mode (in theory, you could run the Hat and Observer apps from different ports on your laptop and switch between them; this would require changing the hard-coded URLs in each app).

## Observer dev

See the Observer branch [here](https://github.com/Synch-Live/Synch.Live1.0/tree/observer_pi) for more detailed information.

1. Clone the Observer branch [here](https://github.com/Synch-Live/Synch.Live1.0/tree/observer_pi)
2. Go to the `python/` folder and create a virtual environment with Python 3.7. This specific version of Python is required to run the `openCV` package successfully on the Observer Pi. If you use a more recent version of Python, you may have trouble getting your code to run when you move it over to the Observer. 
3. Install the requirements by running the following code **from within your virtual environment** (notice the full stop after the e):
```
cd Synch.Live1.0/python
pip install -e.
```
4. TODO: ensure the `/python` folder contains an `/instance` folder for the database and sample video.

5. Install npm on your machine. Use `brew install npm` for Mac and see [here](https://phoenixnap.com/kb/install-node-js-npm-on-windows) for Windows. Once npm is successfully installed (check by running `npm -v` in the command line), navigate to the folder `/python/synch_live/camera/server` and run the following:
```
cd Synch.Live1.0/python/synch_live/camera/server
npm install
```
6. Run the flask app from the `/python` folder with the `--debug` option:
```
cd Synch.Live1.0/python
flask --app synch_live.camera.server run --debug
```
7. Go to `localhost:5000` in your browser. If this doesn't connect, try `127.0.0.1:5000`.

8. Navigate around the app. You should be able to run a test video.

## Hat dev
See the Hats branch [here](https://github.com/Synch-Live/Synch.Live1.0/tree/hats) for more detailed information. 

 1. Clone the Hats branch [here](https://github.com/Synch-Live/Synch.Live1.0/tree/hats)
 2. Go to the `python/` folder and create a virtual environment. If you want to use a single virtual environment for all of your Synch.Live work, then make sure it uses Python 3.10 (which is required to run the `openCV` package successfully on the Observer).  
 3. Install the requirements from [requirements.txt](https://github.com/Synch-Live/Synch.Live1.0/blob/hats/python/leds/requirements.txt)
 4. The Hat app is designed to run on the hats, and therefore has some imported packages that control the hardware. To run this in development mode, you need to comment out the lines in `leds/server/server.py` that relate to `WS2801Headset`. At the time of writing, this includes an import line and an initialisation of the `leds` variable. Effects buttons should appear OK in dev mode, so you can modify visuals, but they will not work if you click them because they utilise hardware controls that are only installed on the hats.

 5. Run the app as follows:
 ```
 cd /python
 python3 leds/server/server.py local
 ```
 6. Go to `localhost:5000` in your web browser. If import errors appear, check again that you have commented out everything related to the `leds` in `server.py`.

 # Troubleshooting

Some recent versions of macOS utilise port 5000 for AirPlay receiver. This can interfere with running the Flask app on port 5000. Sometimes this does not lead to a port-in-use error; the app just fails to load. If you are having mysterious errors on a Mac, check whether anything is listening on your port 5000. If it is, switch off AirPlay receiver (Google to find how to do this on your specific machine).
