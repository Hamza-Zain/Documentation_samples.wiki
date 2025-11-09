Welcome to the Documentation_samples wiki!
IP traffic capturing (Wireshark trace):

From WebEM of 5G20B BTS à diagnostic à IP traffic capturing



It allows you to capture ingress and egress IP traffic of control (C), management (M), user (U) and synchronization (S) planes traffic.

It will generate a wireshark file.
You can collect traces locally or remotely

And you can download the result as a file or watch it in real time using streaming mode.

Press the Start button to initiate the collection and when it is ok click Stop. Then you can generate and download the file.

Notice that we have to capture points:





The points A and B are meaningful in case we are using IPSec gateway (tunnel) on site, hence:
Point A:
The traffic doesn’t pass the IPSec tunnel yet hence the captured traffic is still decrypted and not fragmented yet
Point B:
The traffic has passed the IPSec tunnel yet hence the captured traffic encrypted and fragmented

Most of the time we use capture point A.

Notice that you can start traffic capturing, then navigate to another window or modify some parameters, and later you can return back to the IP traffic capture window to stop traffic capturing and downloading the file to open it with wireshark
i.e. traffic capturing will keep running in the background as long as you didn’t reset the BTS
notice also that traffic capturing raises and alarm as long as it is ongoing

