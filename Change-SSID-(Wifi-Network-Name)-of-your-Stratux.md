## [!! New script to automate the process here. !!](https://github.com/cyoung/stratux/wiki/Change-SSID,-Channel,-or-Encryption)

### This page is left for links only. Please see this link above for the latest info!!


This new version can, not only change the SSID but the channel and encrypt the connection also.


***

After [SSH-ing into your Stratux](https://github.com/cyoung/stratux/wiki/SSH-into-Stratux) you will need to change the contents of a file. 

First NANO! Nano is a text editor for unix operating systems. It is all keyboard based so put away your mouse!

[More info on NANO here!](http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)

If you are using an edimax wifi adaptor the file to edit is: /etc/hostapd/hostapd-edimax.conf

If you are using a RaspberryPi3 or another wifi adaptor the file to edit is: /etc/hostapd/hostapd.conf

Change the line "ssid=stratux" to "ssid=Stratux001" or "ssid=StratuxBob" or whatever.
Some people like to change this to the N-Number of their Aircraft: "ssid=N3558D"

If you cannot find this line in either file then the file to edit is: /etc/hostapd/hostapd.user

You can also change the channel in this file.

channel=9 or channel=2

[More info on wifi channels](https://en.wikipedia.org/wiki/List_of_WLAN_channels#2.4.C2.A0GHz_.28802.11b.2Fg.2Fn.29)

[Choosing the best WIFI channel](http://www.howtogeek.com/197268/how-to-find-the-best-wi-fi-channel-for-your-router-on-any-operating-system/)

Type:

`sudo nano /etc/hostapd/hostapd.conf`

Or

`sudo nano /etc/hostapd/hostapd-edimax.conf`


to open the file in the text editor!


This can be done automatically by a script!
A Reddit user created a great script!!
Thanks THOKK!!!! https://www.reddit.com/user/thokk
https://www.reddit.com/r/stratux/comments/4c0ffw/change_ssid_bash_script/