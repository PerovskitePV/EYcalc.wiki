In order to calculate the spectral and hourly resolved irradiance data for the different locations, you need to download the [SMARTS](https://www.nrel.gov/grid/solar-resource/smarts.html) (Simple Model of the Atmospheric Radiative Transfer of Sunshine) and the [TMY3](https://nsrdb.nrel.gov/about/tmy.html) (Typical Meteorological Year) dataset.

### SMARTS 

In order to download the SMARTS code, you need to [register and agree their license requirements](https://www.nrel.gov/grid/solar-resource/smarts-register.html)! 

Download the files and extract them under:

```tree
Irradiance\Code_SMARTS_295_PC\
|--- Albedo
|--- CIE_data
|--- Documentation
|--- Examples
     ...
|--- smarts.295.exe
|--- smarts295.xls
|--- smarts295bat.exe
```

### TMY3 

You can find the TMY3 datasets on their [website](https://nsrdb.nrel.gov/data-sets/archives.html). Download the National Solar Radiation Database 1991-2005 and extract the files here:

```tree
Irradiance\Dataset_TMY3\
|--- 690150TYA.CSV
|--- 690190TYA.CSV
|--- 690230TYA.CSV
     ...
|--- 912850TYA.CSV
|--- User Manual TMY3.pdf
```

### Calculate the irradiance files

Now everything should be there and you can start to simulate the spectral and hourly resolved realistic irradiance files. 

You can do this by the example code provided in the `main.m`. First select a location from the `User Manual TMY3.pdf` (p 23) and define the code and alias in [Matlab](https://www.mathworks.com/products/matlab.html).

```matlab
CodeLocation  = '722020TYA';
AliasLocation = 'Miami';
```

Next, simulate the irradiance data by calling the irradiance function:

```matlab
Irradiance(CodeLocation, AliasLocation);
```

The irradiance function then calls three sub functions, which 

1. loads the TMY3 dataset for the specified location
2. calculates the clear sky irradiance
3. enhances the irradiance by a simple cloud model

```matlab
% Extract the data from the TMY3 datasets
extractTMY3(Code_location,Alias_location)

% Calculate the irradiance spectra with help of the SMARTS code
calcSMARTS(Code_location,Alias_location)

% Enhance irradiance by a simply clouds model
simpleclouds(Code_location,Alias_location)
```

Once everything is done, the data is stored in the irradiance folder and will look like:

```tree
Irradiance\
|--- Spectra_722020TYA_Miami
	 |--- Irr_spectra_clear_sky.mat
	 |--- Irr_spectra_clouds.mat
	 |--- TMY3_722020TYA_Miami.mat
|--- Spectra_722780TYA_Phoenix
     ...
|--- Spectra_726060TYA_Portland
     ....
```

### ECOSTRESS spectral library

In order to use albedo, you need to download and extract the [ECOSTRESS spectral data](https://speclib.jpl.nasa.gov/) to the following folder:

``` tree
EnergyYield\LibraryEcospec\
|--- artificialblack.txt
|--- artificialwhite.txt
|--- manmade.concrete.constructionconcrete.solid.all.0598uuucnc.jhu.becknic.spectrum.txt
|--- rock.sedimentary.sandstone.coarse.all.greywacke_1.jhu.becknic.spectrum.txt
|--- rock2.sedimentary.sandstone.fine.all.sandstone_1.jhu.becknic.spectrum.txt
     ....
```

Initially, only `artificial black` and `artificial white` are included. If you like add other or define your own grounds, search in the [ECOSTRESS library](https://speclib.jpl.nasa.gov/library) or consult the [ECOSTRESS documentation](https://speclib.jpl.nasa.gov/documents).

### Debugging

On slower systems, it might be needed to modify the delay `pause(0.02)` in the `calcSMARTS()` function:

```matlab
[...]
while exist([location_SmartS,'\smarts295.out.txt'], 'file') ~= 2
    pause(0.02);  % you might need to increase this value a bit
end
while true
    pause(0.02);  % you might need to increase this value a bit
    try
        Data_import = importdata([location_SmartS,'\smarts295.ext.txt'],' ',1);
        break
    catch
        continue
    end
end
[...]
```
