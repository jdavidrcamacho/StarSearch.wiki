As with any other python packages you can import starsearch simply by typing

     import starsearch

As a personal preference, I prefer to do 

     from starsearch.phase3Archive import ESOquery

This is because it makes use of the proper functions to search for phase 3 spectra.
 
A small side note, if you check the python files of this packages, will find a rawArchive.py file made with the idea of downloading raw data. But it is incomplete since our main objective is to download the spectra. Maybe in the near future, I will finish it and release a new version of StarSearch.

The `ESOquery` is our main class and from it with can connect to the ESO server with

     user = ESOquery('YourEsoUserName')

Following this, the password of your ESO account is asked and you just need to enter it and you are ready to go. In some cases, it might ask you the computer password first and then the ESO account password.

Warning! To use this package you need to have an account on ESO! You can make one [here](https://www.eso.org/UserPortal/registration).