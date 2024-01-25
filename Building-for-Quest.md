## Using Android Studio
0. `git clone --recursive https://github.com/amwatson/CitraVR.git`
1. Download and install [Android Studio](https://developer.android.com/studio)
2. In Android Studio, select "Open"
3. Navigate to `[CitraVR project root]/src/android` and click "Ok"
4. In "Build > Select Build Variant", select release or relWithDebInfo as the "Active build variant".
5. Click `Build > Make Project` to build the project. Click `Run > Run 'app'` (or the green 'play' button in the top-right corner of the screen) to build and automatically run on your connected Quest (see "Running on Quest")

## Troubleshooting
1. If Android Studio complains that it cannot find `local.properties`, create a file, `[CitraVR project root]/src/android/local.properties` with the following:
```
sdk.dir=[path to Android SDK]
``` 
The path to the Android SDK can be found at File->Project Structure->SDK Location. 

2. **Slow Emulation** If video/audio runs slowly on a source build than the release, check to confirm you are not building debug. Debug builds run at extremely reduced performance.
   - Click "Build > Select Build Variants" and confirm you are running `nightlyRel`, `nightlyRelWithDebugInfo`, `canaryRel` or `canaryRelWithDebugInfo`

3. If you see an error about "missing glslang --version", you need to install/update glslang on your system