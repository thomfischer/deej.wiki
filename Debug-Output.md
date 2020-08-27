# Debug-Output
This is a list of the possible problems detected by deej-debug and how to fix them.

* `This serial port doesn't exist, check your configuration and make sure it's set correctly.`  
  * Windows:  
Check Device Manager > Ports > USB Serial Device (COM<X>). Set `com port` in config.yaml to COM[X], where [X] represents the corresponding number shown. (e.g. COM5)
* `This serial port is busy, make sure to close any serial monitor or other deej instance.`  
You probably have the serial monitor of the ArduinoIDE or a different program running. Close it, then try again.





