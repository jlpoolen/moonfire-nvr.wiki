# Background
The Raspberry Pi Zero 2 W is a possibility for hardware attached to a camera and microphone to act as a surveillance camera akin to the Reolink models.  Reolinks are highly desirable because their quality is excellent when they work.  Moreover, their price makes placing a camera where it might be stolen affordable -- a stolen camera replacement costs your $40-60 instead of several hundred.  

Negative reasons about Reolink cameras are:

1) Using open source Live555 server as the RTSP server

    A) version was 2013, but recently upgraded by Reolink to August 2020?  No explanation as to why a more recent version, rather than the high watermark was selected.

    B) The owner of the Live555 project, Ross Finlayson of Live Networks, Inc., is not responsive to inquiries about Reolink usage of the software and the specific license requirement that hardware incorporating Live555 be easily up-gradable by the user.  As of December, 2021, upgrades to Reolink cameras, if available, are black box binary blobs built by Reolink installed using Reolink's software (Windows, no Linux).

         i) Live555 will not allow posting in the mailing list if you have a gmail.com domain address for reasons best explained by Ross Finlayson.

        ii) There is no open repository showing the history of the evolution of the code.  The code is made available by downloading a zip file from the Live555 web site.

2) Warranty requires sending *everything* back to Reolink, of if they offer, they might send you a replacement for payment of $8.  If you have saved everything that was shipped with the camera, it will cost you at least $8 to ship back to Reolink in Claremont, California.

3) If a camera stop working, there's nothing you can do except wait for a new one which might take 1-2 weeks.  (Best to have a spare Reolink to cover such a contingency, so if you need 4 cameras, order 5 -- like having a spare tire in your car's trunk.)

# Raspberry Pi Zero 2 W Hardware
# GStreamer overview

https://gstreamer.freedesktop.org/