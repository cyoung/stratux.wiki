## A bit of background. 

It was thougth what would be the best option for having an SDR fail in flight... 
Here is the thoughts:

If 1090 FAIL then you loose some traffic

If 978 FAILS you loose weather/NOTAMS and some traffic

So it seems 978 is more needed because you can just call ATC and get traffic but weather/NOTAMS might be tough from a busy controller

So what did we do. 

We said if you name an SDR(set a serial) then it will be assigned to that frequency you set. 

### SO

If you set the serial to stx:978:33 then that SDR will always be 978

If you set the serial to stx:1090:0 then that SDR will always be 1090

### BUT

If you set one serial to 978 and the other to 0(zero) then if 978 is turned on in the settings and no 978 serial is found then any SDR without 1090 as a serial will be choosen for 978

### Example. 

SDR0 Serial: stx:978:0

SDR1 Serial: stx:0:0

If both SDRs are turned on in the settings and SDR0 fails, SDR1 will take over for 978( This might take a reboot or not. I don't remember)

### BUT

SDR0 Serial: stx:978:0

SDR1 Serial: stx:1090:0

If both SDRs are turned on in the settings and SDR0 fails, SDR1 will only be 1090 and you will loose 978 data

***

Here is a link to the way you calibrate till I get time to either write a script or a walkthrough here

https://www.reddit.com/r/stratux/comments/4d8qof/sdr_string_format/

***
### Script is made!!

https://github.com/cyoung/stratux/wiki/SDR-Serials