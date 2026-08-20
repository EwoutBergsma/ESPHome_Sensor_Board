This repo hosts the yaml code for the hardware last updated by Igor Jensen. This is a collaboration between UFES, Hanze and 2Solve.


# Common issues:

### 1

Problem:
The device does not appear in HA, in the terminal using (for example) [this website](https://web.esphome.io/) over USB you find:
```
[16:24:54][W][openthread:095][ot_main]: SRP client reported an error: Duplicated
[16:24:54][W][openthread:097][ot_main]:   Host: igor-jensen-3
[16:24:54][W][openthread:100][ot_main]:   Service: _esphomelib._tcp
```
This means that the Border Routers think to have another device with the same name (maybe from the previous time you programmed your device).

Solution:
The solution to this problem is to reboot **all** Border Routers (including commercial ones like the Amazon Alexa in the lab).


### 2

Problem:
The wake word does not work when not connected to the Thread network.

This can be cause because the wake word is intended to be used just to wake up the connection to a larger model. The larger model can be hosted on a local or remote server. After the wake word running on the ESP locally, you can then ask more complex stuff to that stronger model hosted on the server.

Solution:
Change the yaml code *or* connect to the Thread network.


### 3

Problem:
My device keeps resetting.

In the terminal using (for example) [this website](https://web.esphome.io/) over USB you find:
```
[16:33:55]E BOD: Brownout detector was triggered
```

Solution:
Limit your power usage. The hardware still has a too weak 3V3 power regulator (also after adding the new capacitors). Common ways of doing this is to lower the Thread Transmit power and the gain of the microphone.

### 4

Problem:
After rebooting the VOC sensor takes a while to update.

Solution:
Wait. That is expected, the sensor is doing a 1 point calibration, it takes about 2 minutes.


### 5
Problem:
I programmed my device, then gave it a new name, and programmed it with this new name now it does not work.

Or, alternatively:
I programmed a device with a name, then programmed a different device with the same name.

Solution:
Good luck, this is annoying to deal with. I have not found a reliable way of fixing it. If you do, please tell me.