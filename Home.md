Simulation tools for the MeerKAT array  
Python implementation using [python-casacore](https://casacore.github.io/python-casacore/index.html#), which can be easily added for pip install from [Radio Astronomy Archive](https://launchpad.net/~radio-astro/+archive/ubuntu/main)


# Installation
Required libraries
numpy, matplotlib, scipy,pyfits,
astropy, python-casacore, casacore-devel?
wsclean, makems,

# Tools
## MeerKAT Subarrays
Telescope layout display tool: [mksarray](https://github.com/ska-sa/mkatsim/wiki/mksarray:-MeerKAT-Subarray-Selector-(unreleased))
* Display MeerKAT telescope array or any subset of antennas selected as a subarray.
* Selected antennas can also be captured to output ITRF location file for use in the PSF simulation tool

## MeerKAT PSF Simulator
Telescope or subarray beam shape simulator: [mkspsf](https://github.com/ska-sa/mkatsim/wiki/mkspsf:-Beam-Shape-Simulator)

## Other (TBD)
* [LST2SAST]
* [Separation & Elevation tools]
* [Calibrators from catalogue]