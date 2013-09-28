*DragonDos* is a command line tool for accessing and manipulating DragonDos
filesystems hosted in virtual diskette images.  In particular, files can be
copied between the virtual DragonDos filesystem and the host Windows filesystem.
The program currently supports the VDK and DSK virtual diskette formats.


Usage
-----

####DragonDos *command filesystem arguments [options]*

See below for a list of valid commands and their arguments and program options.
Command names are not case sensitive. All commands operate on a filesystem, a
virtual disk image file containing a DragonDos filesystem. The program supports
virtual disks in the VDK and DSK formats.

If the program is started without specifying a valid command the program usage
information will be displayed.


Commands
--------

####CHECK *filesystem*

Check the consistency of the virtual filesystem in the file named *filesystem*.
The program will output a message indicating whether the filesystem is healthy
or not. Writing to an unhealthy filesystem can damage the filesystem beyond
repair.


####CREATE *filesystem [tracks] [sectors]*

Create a new virtual filesystem in a file named *filesystem*. Optinonally, specify
the number of tracks and sectors. Only the standard DragonDos configurations are
supported, 40 or 80 tracks and 18 or 36 sectors per track. The default
configuration is 40 tracks and 18 sectors per track.


####DELETE *filesystem {file}*

Delete one or more named files from the virtual filesystem in the file named
*filesystem*.


####DIR *filesystem*

Output a directory listing for the virtual filesystem in the file named
*filesystem*.


####DUMP *filesystem track sector*

Output raw data from a given disk sector to the console.


####FREEMAP *filesystem*

Output a visual "map" of the disk sectors showing which sectors have been
allocated and marked as used by the filesystem.


####READ *filesystem file [localfile]* [-ascii]
####READ *filesystem file tapefile*.CAS *localfile* [-ascii]

The first form of this command reads the file file from the DragonDos filesystem
in *filesystem* and writes the file payload data to *localfile* in the host Windows
filesystem. The resulting file contains only the file payload and no
DragonDos file headers. If *localfile* is omitted, the filename *file* will be used.

In the second form, the file is written to a virtual tape file named
*tapefile*.cas. The file will be named *localfile* in the virtual tape filesystem.
The file will retain its type in the tape filesystem. For example, a DragonDos
BASIC program will be repsented as a Dragon BASIC program in the virtual tape
filesystem. If the file *tapefile*.cas exists, the new file will be appended to

Use the **-ascii** option to decode BASIC programs to its ASCII representation
before writing it to *localfile*.  The program is able to decode Dragon BASIC
programs with DragonDos extensions.  This option only has effect for BASIC 
programs.



####WRITE *filesystem file [localfile]* [-basic] [-native *load start*]
####WRITE *filesystem file tapefile*.CAS *localfile*

The first form of this command copies file *localfile* from the host Windows
filesystem to a file named *file* in the virtual DragonDos filesystem in
*filesystem*. By default, the file will be stored as a DragonDos data file. If the
option **-basic** is given the file is stored as a BASIC program file. If the option
**-native** is used the file is stored as a machine code program with *load* and *start*
as the loading address and execution start address, respectively.

The second form copies the file *localfile* from a virtual Dragon tape filesystem
in *tapefile*.cas and writes the file to the virtual DragonDos filesystem in
*filesystem* using the name *file*. The file will retain its type during this
operation. For example, a Dragon BASIC program will be stored as a DragonDos
BASIC program


Examples
--------

    C:\> DragonDos dir disk.vdk

List all files in the filesystem in the virtual VDK disk named *disk.vdk*.


    C:\> DragonDos read disk.vdk foo.dat bar.dat

Copy the file foo.dat from the filesystem in the virtual VDK disk named 
*disk.vdk*. Store the file payload in the local filesystem using the file name 
bar.dat.


    C:\> DragonDos read disk.vdk foo.bas tape.cas FOO

Copy the file *foo.bas* from the filesystem in the virtual VDK disk named
*disk.vdk*. Store the copy in a virtual cassette file names *tape.cas*. Use the
filename *FOO* in the virtual cassette filesystem. If the DragonDos file is a
BASIC or machine codde program, it will be stored in the cassette filesystem as
the corresponding file type.


License
-------

This program is made available under the BSD open source license. See the file
License.txt for details.