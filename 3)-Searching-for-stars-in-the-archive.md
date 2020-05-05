Once you've done the steps in the previous page, you are ready to start searching for stars. I will not explain all the functions StarSearch has and focus only on the main ones. The documentation of each function is fairly explicit and straightforward (I think) for you to understand what they do.

So let us have a look at what we can find out about **CoRoT-7**.

If you type

     user.searchStar('CoRoT-7')

You should have as a result something like

     <Table length=185>
          ARCFILE               Object    ... REFERENC
           str27                str13     ...  int64  
     --------------------------- ------------- ... --------
     ADP.2014-09-23T11:04:54.053 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:55:13.220 LRa01_E2_0165 ...       --
     ADP.2014-09-23T11:03:06.897 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:52:24.633 LRa01_E2_0165 ...       --
     ADP.2014-09-23T11:04:54.830 LRa01_E2_0165 ...       --
     ADP.2014-09-23T11:01:08.550 LRa01_E2_0165 ...       --
     ADP.2014-09-18T12:12:04.793 LRa01_E2_0165 ...       --
     ADP.2014-09-23T11:03:43.113 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:53:55.047 LRa01_E2_0165 ...       --
     ADP.2014-09-18T12:10:30.393 LRa01_E2_0165 ...       --
          ... ...      ...
     ADP.2014-09-23T11:02:07.987 LRa01_E2_0165 ...       --
     ADP.2014-09-23T11:00:56.547 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:53:17.793 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:54:51.453 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:50:59.620 LRa01_E2_0165 ...       --
     ADP.2014-09-26T16:53:29.547 LRa01_E2_0165 ...       --
     ADP.2016-09-26T07:15:34.541       CoRoT-7 ...       --
     ADP.2016-09-26T07:15:34.547       CoRoT-7 ...       --
     ADP.2016-09-26T07:15:34.551       CoRoT-7 ...       --
     ADP.2016-09-26T07:15:34.557       CoRoT-7 ...       --

This is a table will all the spectra StarSearch found on ESO. It found 185 spectra to be more precise. Is this all the spectra available? Well, most probably it will not be. Our package only searches for spectra of HARPS, FEROS and ESPRESSO spectrographs. If other instruments have observed it will not be included in this search.

The `searchStar` function has other parameters that you can enter to improve your search. 

- `instrument` allows you to select which instrument you want to search for `instrument = 'HARPS'` will give all the results of HARPS.

- `date` allows you to search for only spectra made available past a certain date, by default we set it to `date = '1990-01-23'`.

- `SNR` allows you to search for spectra with a signal-to-noise ratio higher than the SNR value, by default `SNR = 1`.

For a quick search for how many public reduced spectra are available, you can use for example

     user.searchInstrumentSpectra('CoRoT-7', instrument='HARPS')

Giving you the result of 

      {'HARPS': 181}

Meaning that there are 181 spectra files from HARPS public and available to download.

Another function that might come in handy is the `summaryStar`, this gives you a broader picture of the spectra available. In CoRoT-7 case typing

     user.summaryStar('CoRoT-7')

will give you back

     *** SUMMARY of CoRoT-7 ***
     Total number of spectra found: 185

     FEROS spectra: 4 | SNR Quadradratic Sum: 118.40891013770882
     Maximum SNR: 60.7
     Minimum SNR: 56.0

     HARPS spectra: 181 | SNR Quadradratic Sum: 490.88167617054114
     Maximum SNR: 51.3
     Minimum SNR: 11.4


There is also a `summaryList` function that when you enter a text file will a bunch of stars it gives you a summary of all of them. 
