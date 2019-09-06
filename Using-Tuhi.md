# Tuhi Manual

Tuhi has a simple interface with a single goal: make it easy to download the drawings to the host computer for future editing with other programs. Tuhi displays all drawings in reverse chronological order (newest first), grouped by month (see the screenshot below).

<p align="center">
<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/main-window.png" width="50%" alt="A screenshot of the main window">
<p>


Tuhi automatically downloads any drawings from the device when connected. To initialize a connection, just press the button on the device.

**WARNING: Drawings get deleted from the device after downloading.** This is an inherent functionality of the device firmware.

## Registering a device

When Tuhi is first started, it will start the [[registration|Terminology]] process. Follow the instructions which basically consist of: press and hold the button for 6 seconds until the blue light flashes. Then press the button again when prompted. The screenshots below illustrate that process.

<p align="center">
<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/register-step1.png" width="25%" alt="A screenshot of the main window">
<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/register-step2.png" width="25%" alt="A screenshot of the main window">
<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/register-step3.png" width="25%" alt="A screenshot of the main window">
<p>

This process is only required once per device and only on the first startup. However, if the device is registered with other clients (e.g. Wacom Inkspace) the device will need to be re-registered. Tuhi will prompt for that.

## Rotating, saving and deleting a drawing

On mouse-over on any drawing, Tuhi displays the possible actions for this drawing.

<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/drawing-buttons.png" width="30%" align="left" alt="The buttons to interact">

The left-most buttons rotate this single drawing 90 degree steps counter-clockwise or clockwise. The second button from the right is the save button, clicking it will open a standard "save as" dialog. Use this to download the file from Tuhi for further processing.


<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/undo-delete.png" width="30%" alt="the Undo delete dialog" align="right">

The right-most button is the delete button. Unless deleted, the drawing will stay around forever but you **really** don't want to rely on Tuhi as a backup system for your precious drawings. Where a file got accidentally deleted, use the "Undo" button that shows up immediately after deleting a file.

## Zooming and battery state

<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/battery-state.png" width="30%" alt="the zoom slider and battery icon" align="right">

Moving the zoom slider in the top right of the window bar enlarges the thumbnails where needed. This has no effect on the actual drawings which are always in device units, it merely affects the display of those in the Tuhi GUI.

Next to the zoom slider is an icon displaying the battery state of the device. Hovering above this icon will display the battery charge percentage, the icon itself just displays a rough approximation of the charge state.

## Changing the orientation of the device

<img src="https://raw.githubusercontent.com/tuhiproject/tuhi/screenshots/drop-down-menu.png" width="20%" alt="the drop-down menu" align="left">

The drop-down menu shown when you click the hamburger button allows switching between portrait and landscape mode. This is a permanent setting, Tuhi remembers it across restarts. All current and future drawings default to that orientation. You can still rotate individual drawings with the buttons above the drawing itself.

<br/>
<br/>
<br/>
<br/>
<br/>

-----


## Advanced usage: Live mode

It is possible to use the live mode with tuhi. However, this is not shipped in the flatpak, and so people need to start this from git:

```bash
git clone https://github.com/tuhiproject/tuhi.git
cd tuhi
sudo ./tools/tuhi-live.py
```

There are a few pitfalls that may arise:
#### the device has not been paired with tuhi, yet:

```
11:44:38 ERROR: tuhi.wacom: **** Exception: DeviceError.AUTHORIZATION_ERROR ****
```

In that case you need to need to start tuhi (the gui) and follow the above instructions to register your device.
Then you can start the live mode again.

#### the device has not been paired with tuhi through flatpak:

```
11:44:38 ERROR: tuhi.wacom: **** Exception: DeviceError.AUTHORIZATION_ERROR ****
```

You need to run the flatpak in the background for the authorization token to be valid.
Note that tuhi 0.2 has issues with the live mode, so you need to upgrade to v0.3 first.

#### something else happened:

Keep trying. Sometimes, it doesn't work on the first attempt (yes, that's a bug, but hard to reproduce and fix).

