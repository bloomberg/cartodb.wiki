# Fixes mobile

The goal of this wiki is to show the problems and solutions about fixing bugs in mobiles. Also, another issues is that if you emulate the device with the desktop browser, it works. But, it doesn't work if you use a real device. 

Originally, the issues are with Internet Explorer and Windows Mobile:
- [Pan/Zoom events don't work as appropriate on touch-screen Windows 8](https://github.com/CartoDB/cartodb.js/issues/313) -----> [SupportBee ticket](https://cartodb.supportbee.com/tickets/4390616)
- [Pointer events in IE11 on touch-screen Windows laptops do not trigger popups](https://github.com/CartoDB/cartodb.js/issues/223)
- [Layer interaction in IE10/IE11 not working when dragging a leaflet marker](https://github.com/CartoDB/cartodb.js/issues/139)

# Debugging with IE and Mobile Phone
We have a Nokia Lumia 635 in the office. Microsoft Visual Studio is needed if you want to debug it. So, I tried several methods but I had the following problems:
- Virtual Machines.
  - Windows 8.1 Enterprise (64 bits) downloaded from Microsoft Trial (90 days).
  - Virtual Box. It doesn't allow Hyper-V. So, VMware is required. 
  - VMware. You need to active Hyper-V. [Tutorial](http://ukblog.im-mobility.com/running-windows-phone-8-emulator-mac-os)
    - Emulator. You need to configure connection.
  * Result. **Very very** slow. It was impossible to develop/debug with my machine. I tried to assign more memory, but no success.
- Office PC: We have a PC in the office, so I tried it. But, the problems were:
  - 2 GB RAM - And the minimum is 3 GB if you want to install Windows Mobile SDK.
  - Windows 8.1 64 (*no* pro). And pro version is required if you want to emulate.
  * Result: I couldn't use that PC to debug.

## Finally, how I was debugging?
I used *Javascripts alerts*. The problem with this is: I'm not sure if it's correct, because the behaviour with alerts isn't the same than no having alerts (asynchronous).

I was testing with other phones: BQ aquaris 4.5 (Android 4.4/Chrome) and iPhone 4S (iOS 7/Chrome).

*Note*: I had the problem that not all the phones have the same wifi network; and I couldn't do tests with local server (`python -m SimpleHTTPServer`). So, I had to upload the files to my own server.

# Conclusions:
The behaviour of the mobiles (and its browsers) with 'clicks' are very different. For example, when you click on a point (with the finger):
 - Android: touchmove
 - iOS: touchstart
 - Windows Phone: pointerdown

And [wax.cartodb.js](https://github.com/CartoDB/cartodb.js/blob/develop/vendor/wax.cartodb.js) has problems with those different situations. 

@rambo developed a patch about Android and clicks some days ago. But today, he had a similar problem. I was talking with him about some "random" behaviour with clicks. He will work on it too.