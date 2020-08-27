# Troubleshooting
This site will be showing common problems when setting up your mixer with deej and how to fix them.

## First steps
If you experience problems and do not know where to begin, download the [deej-debug.exe](../releases/latest/deej-debug.exe) from the [current release](../releases/latest/) and run it. The console output of deej-debug might show you the root of your problem.  
Please refer to the [Debug output](./debug-output) page for possible output logs, their explanation and possible fixes.
## Common problems
If you are still having trouble, you can try to find a solution in this section.

### "Why does my volume not change at all?"
This is probably a mistake in either the microcontroller script or the config.yaml.  
Run `deej-debug.exe` and try to change the volume on your hardware mixer. See if the terminal prints anything.
* `Adjusting session volume`:  
This might be an unkown bug with deej. Please open an [issue](../issues) or report it on the Discord server.
* No output:  
There seems to be a mistake with your mixer. Please try a different USB port.  
If the problem persists, there might be a mistake in your microcontroller script. Please refer to [Microntroller problems](../microcontroller-problems).

### "Why does the slider for program xyz not work?"
First, check if this still occurs after mapping the program to a different slider. If it does, you probably have deej misconfigured. Please read the [deej config](./deej-config) wiki page.  
If the program works on the new slider, the old one is not working correctly. Please refer to [electronics troubleshooting](./electronics-troubleshooting).

### Unexpected slider behaviour
If moving your slider results in odd changes of your volume, your mixer does probably not work correctly. Please refer to [electronics troubleshooting](./electronics-troubleshooting).