### In the Controller > Input Bindings menu, the mapped button is always "Virtual Device 4"
**Solution:** press "select" + "start" on the gamepad immediately before pressing the binding key. Note: only gamepads can be remapped -- not touch controllers. 
**Explanation:** The gamepad is currently in Quest "gaze cursor" mode, where button presses are being translated into screen taps. "select" + "start" switches it to be in a normal gamepad state. 

### When launching CitraVR, it is impossible to get past the File Browser ("OK" button is unresponsive)
**Solution:** exit CitraVR. In the Quest Settings menu, search for "app permissions". enable the microphone permission on CitraVR and try launching again.

### Top and Bottom screens are not in the center of my vision 
Hold down the "Meta" key on the right controller to recenter.

### I can rebind my gamepad in the settings menu, but the bindings don't work
On the device, delete `[path to userdata folder]/Configs/config.ini` and restart CitraVR
