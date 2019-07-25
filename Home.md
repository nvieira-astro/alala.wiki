Welcome to the alala wiki!

## Installing the required modules 

`alala.py` and `stack.py` were optimized for use on the `irulan` server of McGill University. Using this software is much easier if you have access to this server or some other, but installation instructions are given for those who do not. If you do have access to this server, you should still read the instructions below so that your dependencies are placed in the right location.

`lightcurve.py`, conversely, can be used on any machine that has `astropy` (which comes with most scientific python installations, such as anaconda).  

### astrometry.net 

Follow the instructions for installation given [here.](http://astrometry.net/doc/readme.html#installing) **Make sure to use the bleeding edge version from github**, as older versions of astrometry impose a limit on the number of sources that can be detected in an image, and this poses problems for the typically very dense images taken by WIRCam/MegaCam. 

If you are on `irulan`, add the following to your .bashrc: 

     export PATH="/sbin/:$PATH"
     export PATH="/data/irulan/astrometry:$PATH"
     export PATH="/data/irulan/astrometry/bin:$PATH"

### Ensuring that iraf works correctly 

We assume here that you installed iraf correctly. `pyraf` is a Python wrapper which is used to simplify operation of `iraf`. In order to run `alala` you will need an `iraf` directory in your **home directory**, with a `login.cl` file and `pyraf` and `uparm` directories inside this directory. You can use the `login.cl` included [here](https://github.com/nvieira-mcgill/alala/tree/master/iraf_setup), remembering to change the following lines at the beginning of the file:

     set	home		= "/home/johndoe/iraf/"
     set	imdir		= "/tmp/johndoe/"
     set	cache		= "U_CACHEDIR"
     set	uparm		= "home$uparm/"
     set	userid		= "johndoe"

To match your home directory and user id. 

### astropy, astroquery, photutils 

Installing these is straightforward with `conda`, `pip`, etc. and you likely already have at least `astropy` on your own machine/on whichever server you're accessing. 

# alala

This script is object-oriented and contains two classes: the `RawData` class and its subclass the `Stack`. Here, we will work through an example using WIRCam data. 

Images from WIRCam arrive largely de-trended via CFHT's pipeline 'I'iwi. WIRCam is an array of 4 detectors, each approximately 10' (arcmin) x 10'.  Every file from WIRCam will be a multi-extension fits file, with one extension for each detector. These extensions are usually cubes themselves. The correspondence between the detectors and extensions is:

![](https://github.com/nvieira-mcgill/alala/blob/master/images/wircam_detectors.png?raw=true)

Importantly, the convention for WIRCam is to treat each of these 4 detectors separately. This means that the same star, observed on different detectors, can have a widely varying flux. For this reason, it's important to decide which detector you want to work with. 

Let's say you've put your data in some directory `/data/WIRCam/` and intend to put your stacked, calibrated images in some directory `/exports/WIRCam/workdir/`. Let's initialize a `RawData` object:

     >>> import alala 
     >>> datadir = "/data/WIRCam/"
     >>> stackdir = "/exports/WIRCam/workdir/" # this is not important for the time being 
     >>> rawdata = alala.RawData(datadir, stackdir)

This will examine all of the data in your `datadir` and store it in attributes of the object based on filter and dates. The filters typically in use are Y, J, H, Ks. If you want to see all the files in the Y filter, in order of acquisition time:

     >>> rawdata.Y
     'Y_file1.fits.fz', 'Y_file2.fits.fz' # and many more, probably

If you want to see the date(s) spanned by data: 

     >>> rawdata.date
     '20181106'

If your data spans multiple dates, this will output `'multidate'`, in which case the attribute `rawdata.dates` will contain a list of these dates in chronological order and the attribute `rawdata.dates_dict` will contain these dates, and their corresponding files, in a dictionary. If you want to examine one or more headers in, say, the 2nd extension of these multiextension fits files:

     >>> ext_of_interest = 2
     >>> rawdata.print_headers(ext_of_interest, "FILTER", "EXPTIME")
     FILE            FILTER          EXPTIME
     Y_file1.fits.fz Y               30.0
     Y_file2.fits.fz Y               30.0
     J_file1.fits.fz J               15.0
     J_file1.fits.fz J               15.0
     # and many more 

To decide which detector you want to use, if you know the RA and Dec of the source you care about: 

     >>> ra = 303.8325417
     >>> dec = 15.5173611
     >>> rawdata.locate_WCS(ra, dec)

Will examine 
