****General Purpose Generator****
This section describes the General Purpose Generator in detail. 
Let`s Open GPG.bat!

First is...
4 Line!
That Detect SOURCE.bAT (SOURCE FILE IT`S NOT CUSTOMIZED) and Delete. You Need Only Rename Source File to SOURCE.BAT.

Second is
19 Line!
That Will Write "INSERT_TEXT_HERE" to %OUTPUT%\%FILE_NAME%.txt
So %OUTPUT% is Sign C:\Users\%USERNAME%\Desktop\ at Default. You can change also an open script.
And %FILE_NAME% is Sign Generated_files at Default. That Can Change Also Open Script Like OUTPUT.
Bonus Script is...
REM START COPY HERE
@echo off
set %OUTPUT%=C:\Users\%USERNAME%\Desktop\
set %FILE_NAME%=GENERATED
set Generate=echo Test > %OUTPUT%%FILE_NAME%.txt
%Generate%
exit