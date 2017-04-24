To simulate PSF using the `casacore` tools and `wsclean` process -- an empty measurement set with antenna positions and basic pointing directions must be given

Simulates the beam shape of an array of MeerKAT antennas using
* the same configuration information as [makems](https://github.com/ska-sa/makems/blob/master/doc/makems.pdf) to build a dummy measurement set and
* [wsclean](https://sourceforge.net/p/wsclean/wiki/Home/) to simulate the observations  
Reference: [WSClean: an implementation of a fast, generic wide-field imager for radio astronomy](https://arxiv.org/abs/1407.1943)

### ToDo
 * Add imaging weights, example [insert_weights](https://github.com/ska-sa/katsdpresearch/tree/ar2-psf)

## Required Input
* The antenna positions provided are in ENU or ITRF coordinates provided as config information
* A default makems.cfg file that can be used as configuration information for `makems`   
```
> cat makems.cfg
AntennaTableName=ANTENNAS
NTimes=300
StepTime=86400.
StartFreq=856.0e+06
StepFreq=1671872.0
NFrequencies=512
NBands=1
Declination=-60d00m00.0s
RightAscension=00h00m00.0s
StartTime=2014/01/01/15:00
MSName=makems.MS
MSDesPath=.
NParts=1
WriteImagingColumns=True
WriteAutoCorr=True
```

## Example Usage  

Display available optional parameters:  
`mkspsf --help`

**Snap shot image using default setting**  
`mkspsf --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu`  
MeerKAT antenna positions are provided in ENU coordinates and require the `--enu` flag  
* A CASA ANTENNA table will be generated from the antenna positions provided in the .enu config file
* A CASA measurement set will be simulated using default configuration
* PSF will be simulated and FITS images created  
![psf](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_2017-02-15-19:19.ms_p0-psf.png)  
![slice](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_2017-02-15-19:19.ms_p0-psf-slice.png)  
![uv](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_2017-02-15-19:19-uv.png)

**Snap shot image at a range of declinations, using a pre-existing ANTENNA table**  
`mkspsf --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --ant mkat_ANTENNA/ --dec '-90,-60,-30,10,30'`  
![declination -90 deg](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-90deg_2017-02-15-19:25.ms_p0-psf-slice.png)  
![declination -60 deg](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_2017-02-15-19:25.ms_p0-psf-slice.png)  
![declination -30 deg](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-30deg_2017-02-15-19:25.ms_p0-psf-slice.png)  
![declination 10 deg](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_10deg_2017-02-15-19:25.ms_p0-psf-slice.png)  
![declination 30 deg](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_30deg_2017-02-15-19:25.ms_p0-psf-slice.png)

**Additional variations**  
Single 12 hour synthesis scan, dumping every 256 seconds, starting at a specified date, pointing at declination -30 degrees  
`mkspsf --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --dec -30 --stime 2017/01/01/09:00`

**Concatenated measurement sets**  
4 hour scan (8 half hour scans 1.5 hours apart)  
`mkspsf --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 4 --dtime 1.5 --dt 256 --stime 2014/01/01/09:00`  
![](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_4.00hr-uv.png)

2 hour scan (4 half hour scans 3 hours apart)  
`mkspsf --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 2 --dtime 3 --dt 256 --stime 2014/01/01/09:00`  
![](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_2.00hr-uv.png)

15 minute scan (2 7.5 minute scans 6 hours apart)  
`mkspsf --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00` 
![](https://github.com/ska-sa/mkatsim/blob/master/docs/mkat_-60deg_0.25hr-uv.png)