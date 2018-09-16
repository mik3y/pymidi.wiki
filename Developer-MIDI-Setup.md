Here's how to connect a MIDI device to the demo server, on Mac OS X.

1. Open the program **Apple MIDI Setup**.
2. Open _MIDI Studio_ from the _Window_ menu, if it is not already showing.
3. Double-click on the _Network_ icon.

<img width="660" alt="midi-setup" src="https://user-images.githubusercontent.com/390829/45602143-dd3a4400-b9e6-11e8-9542-41d51e15e2a6.png">

4. Under _Directory_, click the plus sign to add a new host.
5. Set host to `127.0.0.1`, port to `5051`, and name to anything you want, like `local`; and click `OK`.
6. You should now see your host in the Directory pane. Click the checkbox to enable it.

<img width="735" alt="screen shot 2018-09-16 at 7 33 24 pm" src="https://user-images.githubusercontent.com/390829/45602172-65204e00-b9e7-11e8-954b-5cfa6f40686d.png">

7. Start the demo server. In the network window, single click on the `local` device and click `Connect`.
8. Now you can plug in any MIDI USB device, like a keyboard. In the bottom right corner, under **Live Routings**, find your keyboard and select it in the first (outgoing) drop down.

You should now see notes in the debug console!

![image](https://user-images.githubusercontent.com/390829/45602161-27232a00-b9e7-11e8-921b-9e60c24e7565.png)
