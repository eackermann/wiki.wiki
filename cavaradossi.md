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

**swap times and daily schedule**
* 00:00 - sd16 / sd01 --- Etienne's shift starts
* 01:30 - sd01 / sd02 
* 03:00 - sd02 / sd03
* 04:30 - sd03 / sd04
* 06:00 - sd04 / sd05 --- move rat upstairs
* **07:30 - sd05 / sd06 --- experiment starts**
* **09:00 - sd06 / sd07**
* **10:30 - sd07 / sd08 --- experiment ends**
* 12:00 - sd08 / sd09 --- feed, weigh, fill out log, rat back in home cage
* 13:30 - sd09 / sd10 --- Etienne back in home cage [Zzzz Zzzz]
* 15:00 - sd10 / sd11 --- Zzzz Zzzz
* 16:30 - sd11 / sd12 --- Zzzz Zzzz
* 18:00 - sd12 / sd13 --- Etienne gets ready for Brochstein
* 19:30 - sd13 / sd14 --- process data in Brochstein, up until sd08
* 21:00 - sd14 / sd15
* 22:30 - sd15 / sd16 --- Zzzz Zzzz (in office)
* 24:00 - sd16 

**data storage requirements**
270 bytes per packet at 30,000 packets per second ==> approx 27 GB per hour ==> 650 GB per day. Ideally I would record continuously for one week ==> 4.5 TB of data

**long-term schedule**
* Wed 14 --- put Cav on food deprivation, and run on linear track
* Thu 15 --- linear track and w-maze habituation? [check with Caleb]
* Fri 16 --- full first day of experiment, but don't expect place cells on w-maze?
* Sat 17 ---
* Sun 18
* Mon 19
* Tue 20
* Wed 21
* Thu 22
* Fri 23 --- take Cavaradossi off of food deprivation

## Big questions

1. when shall we lower tetrodes / look at tethered data?
1. where shall I store all the data, or is cloud-based sufficient for now?
1. when shall I start w-maze?
1. 