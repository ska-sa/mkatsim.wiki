## Simple quick layout  
`mksarray --enu ../config/mkat_antennas.enu --layout -o`  
<ADD LAYOUT display>

## Antenna locations on EARTH grid using astropy coordinates  
`mksarray --enu ../config/mkat_antennas.enu --map`  
<ADD EARTH MAP here>

## Selection of default subarrays : mkat, mkatcore, ar1, ar2  
`mksarray --enu ../config/mkat_antennas.enu --sub ?`  
`mksarray --enu ../config/mkat_antennas.enu --sub ar1 -v`

## Selection of user defined antennas: <list of antennas>  
`mksarray --enu ../config/mkat_antennas.enu --ant 'm001,m006,m010,m014,m021,m025,m031,m034' -v`

## Output of .itrf file for use in PSF simulator  
`mksarray --enu ../config/mkat_antennas.enu --ant 'm001,m006,m010,m014,m021,m025,m031,m034' -s`  
```
> cat subarray.itrf
X Y Z diameter station mount
5109315.718269 2006522.711583 -3239133.110078 13.5 m010 ALT-AZ
5109239.252269 2006862.796583 -3239135.825078 13.5 m001 ALT-AZ
5109508.292269 2006726.869583 -3239133.746078 13.5 m014 ALT-AZ
5109209.380269 2006739.158583 -3239134.864078 13.5 m006 ALT-AZ
5108931.649269 2006707.341583 -3239136.165078 13.5 m021 ALT-AZ
5109585.420269 2007006.276583 -3239135.330078 13.5 m034 ALT-AZ
5109045.636269 2007260.190583 -3239139.246078 13.5 m025 ALT-AZ
5109474.186269 2007128.331583 -3239136.846078 13.5 m031 ALT-AZ
```