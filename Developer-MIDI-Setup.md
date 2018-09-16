Here's how to connect a MIDI device to the demo server, on Mac OS X.

1. Open the program **Apple MIDI Setup**.
2. Open _MIDI Studio_ from the _Window_ menu, if it is not already showing.
3. Double-click on the _Network_ icon.
4. Under _Directory_, click the plus sign to add a new host.
5. Set host to `127.0.0.1`, port to `5051`, and name to anything you want, like `local`; and click `OK`.
6. You should now see your host in the Directory pane. Click the checkbox to enable it.
7. Start the demo server. In the network window, single click on the `local` device and click `Connect`.
8. Now you can plug in any MIDI USB device, like a keyboard. In the bottom right corner, under **Live Routings**, find your keyboard and select it in the first (outgoing) drop down.

You should now see notes in the debug console!