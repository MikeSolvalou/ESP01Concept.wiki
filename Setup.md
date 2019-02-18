## 1. Connect ESP-01 to PC via a USB-to-Serial converter[1].

Aside (if you want to load new software onto the ESP-01): These can power the ESP-01 (it needs 3.3V, not 5V) and let it exchange data with the PC via USB. But, to load a new program into the ESP-01's flash memory, its GPIO0 pin must be held low on power-on or reset so it boots into programming mode [2][3]. Some USB-to-Serial converters can do this automatically, but some can't, so you'll have to solder something on to it to help you accomplish this manually. Also, pulling the RESET pin low will reset the ESP-01 without removing power.

## 2. Start a serial monitor program.

This lets you exchange data (characters) with the ESP-01. The Arduino IDE's serial monitor is suitable. Start the IDE, select Tools > Port, then select the port the ESP-01 is plugged into. Then click the Serial Monitor button (or Tools > Serial Monitor). Set the serial monitor to communicate at a baud rate of 115200 bits/second (ESP-01's default), and select "Both NL and CR" (appends a carriage return (CR) and linefeed (LF) (also called newline) character to every transmission).

Alternatives include: PuTTY.

## 3. Send the following commands[4][5] to the ESP-01 via the serial monitor and USB connection.

ESP-01 expects every command to end with CR and LF. Red LED indicates power on. Blue LED indicates transmission on serial interface. By default, the ESP-01 echoes the commands back to the PC, preceding the response.

`AT`       Just returns OK to acknowledge it got the command.

`AT+GMR`       Prints firmware version.

`AT+CWMODE=1`       Sets ESP-01 to act as a 'station', instead of an 'access point'.

`AT+CWJAP="SSID","password"`       Connect to a network using the given SSID (name) and password.

`AT+CIFSR`       (Optional) Prints the ESP-01's IP address on this network.

`AT+CIPSTART="TCP","192.168.1.9",8005`       Open a TCP connection to a particular IP address and port. Ensure the Java TCP server is already running on the machine with that IP address, and on that port.

`AT+CIPSTATUS`       (Optional) Check network connection status. '3' means 'connected'.

`AT+CIPSEND=7`       Prepare to send 7 bytes through the TCP connection, over the WiFi link.

`abcde`              The next 7 bytes the ESP-01 receives from the serial monitor will be sent through the TCP connection, over the WiFi link. If you include terminating CR and LF characters (you don't have to, since this isn't an AT-command), they count as a byte each. If the ESP-01 receives any data through the TCP connection it'll be forwarded to the serial monitor, preceded by `+IPD`, and its length in bytes.

`AT+CIPCLOSE`       Close TCP connection.

`AT+CWQAP`       Disconnect from network.


![ESP-01 usage demo.](https://i.imgur.com/kRL2tvq.png)


## References

[1] https://http2.mlstatic.com/adaptador-usb-para-esp8266-tipo-esp-01-driver-ch340g-D_NQ_NP_793303-MLB27778545948_072018-F.jpg

[2] https://en.wikipedia.org/wiki/ESP8266#/media/File:ESP8266_01_PinOut.png

[3] ESP-01/07/12 Series Modules User's Manual, pg7. http://wiki.ai-thinker.com/_media/esp8266/a000um01a3.pdf

[4] AT command examples. http://wiki.ai-thinker.com/_media/esp8266/docs/4b-esp8266_at_command_examples_en_v1.3.pdf

[5] AT instruction set. http://wiki.ai-thinker.com/_media/esp8266/docs/4a-esp8266_at_instruction_set_en_v1.5.4.pdf
