WPKG-GP Client relies on a special xml file to inform the user of pending updates so it wont need true access to the wpkg configuration.
This file should be generated on the server and contains every package id and current revision number, no other information is added. 
WPKG-GP Client downloads this file from a webserver and compares it to the local wpkg.xml on the client.

I have written a small python script that generates this file, you only have to specify a input folder (containing the wpkg package xmls) and an output file.  On my own wpkg server i created a cronjob that will automaticly do this every 30 mins.

This method was a quick and easy implementation for informing users of updates, but as you may guess this only works for software that is allready installed on the client system, at the moment it wont inform the user of new installations.

More detailed informations and instructions will follow soon.