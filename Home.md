# Welcome to the DeltaDateTaken wiki!
DeltaDateTaken is a Windows command line program that can calculate the number of hours between two image files using their Date Taken metadata.

## Usage
Executing DeltaDateTaken without any parameter will provide some quick help on the usage of the application:

![Usage information for DeltaDateTaken](http://www.wtblock.org/images/save/DeltaDateTakenUsage.jpg)

The scenario I was trying to address while working on photographs from 2009 was that my family members on the trip all were using the same camera model, that unlike modern smart phones, did not automatically set the date and time. One family member had the date and time incorrectly set and another member changed the batteries in the camera and the time reset to midnight, but the date was correct. A third camera was correctly setup.

Since modern photograph viewing applications organize photographs by the date taken metadata of the images, I noticed that I had photographs from the same vacation at multiple time periods.

## Example
The way I addressed this issue was to locate an image from each set that was of the same subject matter:

![Example setup for DeltaDateTaken](http://www.wtblock.org/images/save/DeltaDateTakenExample.jpg)

The images above are of the same structure at Disney World, but one was taken by Joe whose camera had the correct date and time, and by Mark whose camera had the wrong date and time.

Running DeltaDateTaken on these images yielded the following:

![Running DeltaDateTaken](http://www.wtblock.org/images/save/DeltaDateTakenRun.jpg)

The first filename in the command line is the reference file that has the correct date and time.

The second filename in the command line is the offset file that is offset from the correct date and time.

The output of the program displays the Date Taken metadata for each file followed by the difference in the two dates in hours. The negative number (-1541.167778 hours) indicates the offset file is in the future and needs to have its date reduced in order to match the reference file's Date Taken.

## Mitigation
In order to mitigate this issue, I used another program called OffsetHours which is documented here:

[Welcome to the OffsetHours wiki!](https://github.com/wtblock/OffsetHours/wiki)

OffsetHours is intended to modify a large block of files using the same offset which is appropriate since the time offset between Joe and Mark will be constant, unless of course one of them changed the date and time on the camera in the middle of the day. That did not happen in my case. 

Here is the command line I used to mitigate this issue:

![Using OffsetHours to mitigate disparaging Date Taken image times](http://www.wtblock.org/images/save/OffsetHoursMitigation.jpg)

In the example I am using wild cards in the given pathname to illustrate that more than one file can be modified at a time and also to avoid changing Joe's image since it is already correct. The offset we generated with DeltaDateTaken is the last parameter in the command line. Here is what the test folder looks like now:

![Change to the test folder after running OffsetHours](http://www.wtblock.org/images/save/OffsetHoursAfterFolder.jpg)

The only change is the creation of a new folder called "Corrected" which contains the corrected files. OffsetHours supports recursion into sub-folders, so not modifying original data is crucial to avoid some serious accidents with your family photos.

Here is the content of the Corrected folder:

![Corrected folder only contains one file](http://www.wtblock.org/images/save/OffsetHoursCorrectedFolder.jpg)

Since the command line contained a wild card to filter out files that were not to be modified, there in only Mark's image which has a modified Date Taken. 

## Final Results
After moving the image from the Corrected folder to the original Camera Roll folder, the files look like this:

![The two images are not time and date aligned](http://www.wtblock.org/images/save/MissionAccomplished.jpg)

The Mark image now has the same Date Taken value as Joe's.

***
