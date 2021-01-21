This page contains information about using the _new_ beam profiles added here, relative to the UCLA-Plasma-Simulation-Group/QuickPIC-OpenSource master branch. Beam profiles included there can be found on the [QuickPIC-OpenSource Wiki](https://github.com/UCLA-Plasma-Simulation-Group/QuickPIC-OpenSource/wiki/Input-File-for-QuickPIC). There is also a new parameter for all beam profiles, **tstart**, including those not listed here.


### 4. Longitudinally Piecewise beam with Twiss parameters

**Input File parameters**

"**profile**" : 4 -- The profile ID for longitudinally piecewise beam with Twiss parameters. Each beam particle has the same charge.

"**evolution**" : logical -- If it is true, the code will push the beam particles every time step after tstart.

"**tstart**" : integer -- The number of 3D time steps after which to start pushing the beam. The beam will still deposit EM field sources onto the grid before tstart.

"**np**" : integer array(3) -- The product of three components is the total number of simulated particles for this beam.

"**npmax**" : integer -- The number of particles the code will allocate memory for each MPI processors.

"**q**" : real -- The charge for each beam particle. E.g., it is -1.0 for an electron and 1.0 for a proton or positron.

"**m**" : real -- The rest mass for each beam particle. E.g. it is 1.0 for an electron and 1836.15267389 for a proton.

"**gamma**" : real -- The Lorentz facter for the average energy of the particle beam.

"**peak_density**" : real -- The peak beam density.

"**piecewise_fz**" : real array(*) -- The longitudinal piecewise density values for the beam.

"**piecewise_z**" : real array(*) -- The longitudinal piecewise z values for the beam.

> Note that this array should be monotonically increasing. The size of "piecewise_density" should be the same as the size of "piecewise_s"

"**quiet_start**" : logical -- If it is true, the code will initialize the beam particles using the "quiet start" method.

"**center**" : real array(3) -- The coordinates of the beam center.

"**sigmaz**" : real -- The rms value for the beam size in z direction.

"**sigma_vz**" : real -- The rms value for the beam momentum in z direction.

"**centroid_x**" : real array(3) -- The parameters define the centroid of the beam in x direction.

"**centroid_y**" : real array(3) -- The parameters define the centroid of the beam in y direction.

"**alpha**" : real array(2) -- The alpha parameter for the beam in two transverse directions.

"**beta**" : real array(2) -- The beta parameter for the beam in two transverse directions.

> Note that beta is normalized by the plasma skin depth.

"**emittance**" : real array(2) -- The normalized emittance for the beam in two transverse directions.

> Note that emittance is normalized by the plasma skin depth.


"**diag**" : session array(*), optional -- See examples below

### 5. Special profile: Longitudinally Piecewise beam with Twiss parameters (Heaviside+wall)

This profile takes identical input to Profile 4. Instead of a transverse Gaussian profile, it produces a transverse profile that is a radially symmetric plateau [1.0 for `r < a` and 0.0 otherwise], plus a circular 'wall' of thickness `d` from `r = a-d` to `r = a`. The height of the wall is modulated as `1.0 cos(2 phi)` where `phi` is the azimuthal angle in the x-y plane, so that the number density is non-negative everywhere.

The radial size of the plateau and width of the wall are calculated using the unequal beta and emittance values. 

The radial size of the plateau is 
`a = sqrt[2(sigma_x^2 + sigma_y^2)]`, 

and the wall thickness is chosen as
`d = a(1 - [(1 - 4H)^(1/4)])`, 

where `H = abs(sigma_x^2 - sigma_y^2) / a^2`

so that the std. dev. in x and y, `sigma_x` and `sigma_y`, calculated from beta and emittance, are preserved.

**IMPORTANT**: Note that `d = a` for `H = 0.25`. Therefore, the beam aspect ratio, `h = sigma_y/sigma_x` **must** be: `1/3 < h^2 < 3 --> 0.58 < h < 1.73` or the behaviour is undefined. This is a limitation of using only a `cos (2 phi)` term.


**Input File parameters**

"**profile**" : 5 -- The profile ID for longitudinally piecewise, transverse Heaviside+wall beam with Twiss parameters. Each beam particle has the same charge.

"**evolution**" : logical -- If it is true, the code will push the beam particles every time step after tstart.

"**tstart**" : integer -- The number of 3D time steps after which to start pushing the beam. The beam will still deposit EM field sources onto the grid before tstart.

"**np**" : integer array(3) -- The product of three components is the total number of simulated particles for this beam.

"**npmax**" : integer -- The number of particles the code will allocate memory for each MPI processors.

"**q**" : real -- The charge for each beam particle. E.g., it is -1.0 for an electron and 1.0 for a proton or positron.

"**m**" : real -- The rest mass for each beam particle. E.g. it is 1.0 for an electron and 1836.15267389 for a proton.

"**gamma**" : real -- The Lorentz facter for the average energy of the particle beam.

"**peak_density**" : real -- The peak beam density.

"**piecewise_fz**" : real array(*) -- The longitudinal piecewise density values for the beam.

"**piecewise_z**" : real array(*) -- The longitudinal piecewise z values for the beam.

> Note that this array should be monotonically increasing. The size of "piecewise_density" should be the same as the size of "piecewise_s"

"**quiet_start**" : logical -- If it is true, the code will initialize the beam particles using the "quiet start" method.

"**center**" : real array(3) -- The coordinates of the beam center.

"**sigmaz**" : real -- The rms value for the beam size in z direction.

"**sigma_vz**" : real -- The rms value for the beam momentum in z direction.

"**centroid_x**" : real array(3) -- The parameters define the centroid of the beam in x direction.

"**centroid_y**" : real array(3) -- The parameters define the centroid of the beam in y direction.

"**alpha**" : real array(2) -- The alpha parameter for the beam in two transverse directions.

"**beta**" : real array(2) -- The beta parameter for the beam in two transverse directions.

> Note that beta is normalized by the plasma skin depth.

"**emittance**" : real array(2) -- The normalized emittance for the beam in two transverse directions.

> Note that emittance is normalized by the plasma skin depth.


"**diag**" : session array(*), optional -- See examples below

### 6. Longitudinally cut Gaussian beam with Twiss parameters

This is derived from [the format of Profile 2](https://github.com/UCLA-Plasma-Simulation-Group/QuickPIC-OpenSource/wiki/Input-File-for-QuickPIC#2-transversely-bi-gaussian-and-longitudinally-piece-wise-beam), except that particles with z < zcut (ahead of zcut) are not loaded. 

"**profile**" : 6 -- The profile ID for Tri-Gaussian beam with the same charge for each beam particle.

"**evolution**" : logical -- If it is true, the code will push the beam particles every time step after tstart.

"**tstart**" : integer -- The number of 3D time steps after which to start pushing the beam. The beam will still deposit EM field sources onto the grid before tstart.

"**np**" : integer array(3) -- The product of three components is the total number of simulated particles for this beam.

"**npmax**" : integer -- The number of particles the code will allocate memory for each MPI processors.

"**q**" : real -- The charge for each beam particle. E.g., it is -1.0 for an electron and 1.0 for a proton or positron.

"**m" **: real -- The rest mass for each beam particle. E.g. it is 1.0 for an electron and 1836.15267389 for a proton.

"**gamma**" : real -- The Lorentz facter for the average energy of the particle beam.

"**peak_density**" : real -- The peak beam density.

"**quiet_start**" : logical -- If it is true, the code will initialize the beam particles using the "quiet start" method.

"**center**" : real array(3) -- The coordinates of the beam center.

"**sigma**" : real array(3) -- The rms values for the beam size in each direction.

"**zcut**": real -- The z distance from the leading edge of the window for which no particles will be initialized

"**sigma_v**" : real array(3) -- The rms values for the beam momentum in each direction.

"**centroid_x**" : real array(3) -- The parameters define the centroid of the beam in x direction. The centroid along \xi) is m, where m is the beam center in m direction.

"**centroid_y**" : real array(3) -- The parameters define the centroid of the beam in y direction. The centroid along m is m, where m is the beam center in m direction.

"**diag**" : session array(*), optional -- See end of page

### 7. Longitudinally piecewise, transversely Gaussian beam using Twiss parameters with sinusoidal centroid offset

Allow a longitudinal multi-wavenumber sinusoidal shift to applied to the transverse centroid of a beam consisting of multiple (amplitude, wavenumber, phase, xy-plane angle) combinations. See parameter definitions below for scope.

**Input File parameters**

"**profile**" : 7 -- The profile ID for longitudinally piecewise beam with Twiss parameters. Each beam particle has the same charge.

"**evolution**" : logical -- If it is true, the code will push the beam particles every time step after tstart.

"**tstart**" : integer -- The number of 3D time steps after which to start pushing the beam. The beam will still deposit EM field sources onto the grid before tstart.

"**np**" : integer array(3) -- The product of three components is the total number of simulated particles for this beam.

"**npmax**" : integer -- The number of particles the code will allocate memory for each MPI processors.

"**q**" : real -- The charge for each beam particle. E.g., it is -1.0 for an electron and 1.0 for a proton or positron.

"**m**" : real -- The rest mass for each beam particle. E.g. it is 1.0 for an electron and 1836.15267389 for a proton.

"**gamma**" : real -- The Lorentz facter for the average energy of the particle beam.

"**peak_density**" : real -- The peak beam density.

"**piecewise_fz**" : real array(*) -- The longitudinal piecewise density values for the beam.

"**piecewise_z**" : real array(*) -- The longitudinal piecewise z values for the beam.

> Note that this array should be monotonically increasing. The size of "piecewise_density" should be the same as the size of "piecewise_s"

"**quiet_start**" : logical -- If it is true, the code will initialize the beam particles using the "quiet start" method.

"**center**" : real array(3) -- The coordinates of the beam center.

"**sigmaz**" : real -- The rms value for the beam size in z direction.

"**sigma_vz**" : real -- The rms value for the beam momentum in z direction.

"**centroid_x**" : real array(3) -- The parameters define the centroid of the beam in x direction.

"**centroid_y**" : real array(3) -- The parameters define the centroid of the beam in y direction.

> Note: partition allocation is done _before_ these two offsets are added. There may be undefined behaviour for certain y-offsets, so using x-offsets only where possible is recommended. This will be addressed in a future update.

"**alpha**" : real array(2) -- The alpha parameter for the beam in two transverse directions.

"**beta**" : real array(2) -- The beta parameter for the beam in two transverse directions.

> Note that beta is normalized by the plasma skin depth.

"**emittance**" : real array(2) -- The normalized emittance for the beam in two transverse directions.

> Note that emittance is normalized by the plasma skin depth.

**Centroid perturbation parameters** are defined as

"**cen_c0**" : real array(*) -- list of centroid amplitudes `plasma skin depths`

"**cen_k**" : real array(*) --  centroid wavenumbers `1 / plasma skin depths`

"**cen_start**" : real array(*) --  starting xi-positions (must be positive) `plasma skin depths`

"**cen_angle**" : real array(*) --  direction for 'positive' centroid offset in xy plane `radians: counterclockwise angle from positive x-axis`

"**cen_phase**" : real array(*) -- sine phase values at each cen_start `radians`

so that they can be combined as:
> `offset_x_i = c0_i COS(angle_i) SIN( k_i(z - start_i) + phase_i)`

> `offset_y_i = c0_i SIN(angle_i) SIN( k_i(z - start_i) + phase_i)`

> `total_offset = [ SUM over i (offset_x_i) , SUM over i (offset_y_i) ]`

"**diag**" : session array(*), optional -- See examples below


## Diagnostics ("diag" : ) examples

**Example 1 : 3D beam charge density**


    "name" : ["charge"],
    "ndump" : 1


"**name**" : string array(*)-- Available option is "charge" for dumping beam charge density.

"**ndump**" : integer -- For ndump = i, the code will dump the data every i time steps. If i = 0, the code will not dump the data.

**Example 2** : 2D slice of the beam charge density


    "name" : ["charge"],
    "ndump" : 1,
    "slice" : [["xz", 129],["yz",129],["xy",20]]


"**name**" : string array(*) -- Available option is "charge" for dumping beam charge density.

"**ndump**" : integer -- For ndump = i, the code will dump the data every i time steps. If i = 0, the code will not dump the data.

"**slice**" : array(*) -- Each component is a two-componet array containing a string and an integer. The string is "xz", "yz" or "xy" indicating the slice orientation. The integer is the position of that slice in the cell number.

Note that the position of the center slice in x (y, z) in the box is m.

**Example 3** : Particle raw data for the beam.

    "name" : ["raw"],
    "ndump" : 1,
    "sample" : 10

"**name**" : string array(*) -- Available option is "raw" for dumping beam particle raw data

"**ndump**" : integer -- For ndump = i, the code will dump the data every i time steps. If i = 0, the code will not dump the data.

"**sample**" : For sample = i, the code will dump one particle raw data from every i particles.
