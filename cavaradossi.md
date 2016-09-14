# Cavaradossi—continuous wireless multi environment recording

**Description**
18 (out-of-20) wireless SpikeGadgets headstage. 500 mAh batteries for approx 90 minute SD recordings.

**coordinates:** -3.6 mm AP and 2.4 mm ML, on the right side.

**surgery:** August 29, 2016

**experimental plan (to be completed daily):** 
3.5--4 hrs per experiment
* |battery| --> sleep --> w-maze --> sleep --> linear track --> sleep --> |battery| --> w-maze --> sleep --> |battery|
* |battery| --> (15 min) --> (15 min) --> (15 min) --> (15 min) --> (15 min) --> |battery| --> (15 min) --> (60 min) --> |battery|
* |battery| --> (20 min) --> (20 min) --> (20 min) --> (20 min) --> (20 min) --> |battery| --> (20 min) --> (60 min) --> |battery|
In addition, I will endeavor to swap SD cards every 90 minutes, and expect to lose 10 minutes per swap.

Procedure to swap:

**procedure to store data**
1. run pcheck.exe on card, and copy output into .pcheck file
1. extract SD card on Windows machine
1. record extraction on Google form
1. upload to Google drive (era3)
1. writeConfig 128
1. enable card for recording

**swap times and schedule**
* 00:00 -      ---- Etienne's shift starts
* 01:30 - sd01 
* 03:00 - sd02
* 04:30 - sd03
* 06:00 - sd04 --- move rat upstairs
* 07:30 - sd05 --- experiment starts
* 09:00 - sd06 
* 10:30 - sd07 --- experiment ends
* 12:00 - sd08 --- feed, weigh, fill out log, rat back in home cage
* 13:30 - sd09 --- Etienne back in home cage
* 15:00 - sd10
* 16:30 - sd11
* 18:00 - sd12 --- Etienne might need to get ready for Brochstein (otherwise, sleep some more)
* 19:30 - sd13 --- process data in Brochstein, up until sd08
* 21:00 - sd14
* 22:30 - sd15 
* 24:00 - sd16

**data storage requirements**
270 bytes per packet at 30,000 packets per second ==> approx 27 GB per hour ==> 650 GB per day