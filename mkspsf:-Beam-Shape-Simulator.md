To simulate psf using the casacore tools and wsclean process -- an empty measurement set with antenna positions and basic pointing directions must be given

Simulates the beam shape of an array of MeerKAT antennas using
* the same configuration information as [makems](https://github.com/ska-sa/makems/blob/master/doc/makems.pdf) to build a dummy measurement set and
* [wsclean](https://sourceforge.net/p/wsclean/wiki/Home/) to simulate the observations  
Reference: [WSClean: an implementation of a fast, generic wide-field imager for radio astronomy](https://arxiv.org/abs/1407.1943)

Python implementation using [python-casacore](https://casacore.github.io/python-casacore/index.html#), which can be easily added for pip install from [Radio Astronomy Archive](https://launchpad.net/~radio-astro/+archive/ubuntu/main)

## Required Input
* The antenna positions provided are in ENU coordinates provided as config information
* A default .cfg file that can be used as configuration information for makems

## Basic Functionality

Display available optional parameters:

```
python mkatSimulator.py --cfg ../config/makems.cfg
python mkatSimulator.py --cfg ../config/makems.cfg -h
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --dec '-90,-60,-30,10,30'
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dtime 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256 --dtime 0
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256 --dtime 0
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 4 --dtime 1.5 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 2 --dtime 3 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 0.25 --dtime 6 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256
cp mkatSimulator.py testme.py
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 -h
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -90,-60,-30,0
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -30
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -60,-30
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
mv mkatSimulator.py mkatSimulator.py.bak
git co mkatSimulator.py
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -60,-30
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --ant mkat_ANTENNAS/ --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -60,-30
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -60
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --dec -60,-30
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --integration 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:001
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 0.25 --dtime 6 --dt 256 --stime 2014/01/01/09:00
python mkatSimulator.py --cfg ../config/makems.cfg --enu ../config/mkat_antennas.enu --synthesis 12 --dt 256 --stime 2014/01/01/09:00
```