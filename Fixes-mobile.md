# Fixes mobile

## Introduction

The goal of this wiki is to show the problems and solutions about fixing bugs in mobiles. Also, another issues is that if you emulate the device with the desktop browser, it works. But, it doesn't work if you use a real device. 

Originally, the issues are with Internet Explorer and Windows Mobile:
- [Pan/Zoom events don't work as appropriate on touch-screen Windows 8](https://github.com/CartoDB/cartodb.js/issues/313) -----> [SupportBee ticket](https://cartodb.supportbee.com/tickets/4390616)
- [Pointer events in IE11 on touch-screen Windows laptops do not trigger popups](https://github.com/CartoDB/cartodb.js/issues/223)
- [Layer interaction in IE10/IE11 not working when dragging a leaflet marker](https://github.com/CartoDB/cartodb.js/issues/139)

## Debugging with IE and Mobile Phone

### Initial problems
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

### Finally, how I was debugging?
I was using *Javascripts alerts*. The problem with this is: I'm not sure if it's correct, because the behaviour with alerts isn't the same than no having alerts (asynchronous).

So finally, I used my personal laptop (*Lenovo/Dual Core/4GB Ram/Win8*). 

The requirements are:
 - Windows 8 Profesional 
 - 64 bits
 - 3 GB (Windows Mobile SDK installation)

*Note*: I didn't have W8 Profesional version, so I had to use VMware with that version. It's important to use VMware (and not VirtualBox) because Hyper-V is required. [Installation tutorial](http://social.technet.microsoft.com/wiki/contents/articles/22283.how-to-install-hyper-v-on-vmware-workstation-10.aspx) The reason is because you need to "emulate" Windows Phone Emulator (although you use a real device).

### Steps:
0. Using Win8 Profesinal.
1. Install Microsoft Visual Studio 2013 Community.
2. Intall Windows Phone SDK.
3. Connect your device (USB enabled)
4. Run Windows Phone Developer Power Tools (8.1)
5. Click on connect.
6. Run Visual Studio 2013.
7. Debug-> Other Debug Targets -> Debug Windows Phone Internet Explorer **(Ctrl + Shift + P)**
8. Enter the URL...and start to debug!

## Testing
I was testing with other phones: 
 - BQ aquaris 4.5 (Android 4.4/Chrome)
 - OnePlus One (Android 4.4/Chrome)
 - iPhone 4S (iOS 7/Chrome) 
 - Lumia 625 (Window Mobile 8.1 / Internet Explorer 11)

# Conclusions:
The behaviour of the mobiles (and its browsers) with 'clicks' are very different. For example, when you click on a point (with the finger):
 - Android: touchmove
 - iOS: touchstart
 - Windows Phone: pointerdown

Another problem is: Leaflet vs Google Maps events. They have their own behaviour **for each browser and device**. For example: clicking on a map. Google triggers mouseDown and then touchstart, and Leaflet only triggers touchstart. So, Google is launching a mousedown although it's a mobile.