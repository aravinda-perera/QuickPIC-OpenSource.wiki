## New Profile: Longitudinally Piecewise, Transverse Twiss. m=2 mode achieved using a 'wall' with phi-dependent height around a circular plateau.

The radial size of the plateau and width of the wall are calculated using the unequal beta and emittance values. The radial size of the plateau is 
`a = sqrt[2(sigma_x^2 + sigma_y^2)]`, 

and the wall width is 
`d = a(1 - [(1 - 4H)^(1/4)])`, 

where `H = (sigma_x^2 - sigma_y^2) / a^2`

**IMPORTANT**: aspect ratio, `h = sigma_y/sigma_x` must be: `7/9 < h^2 < 9/7 --> 0.882 < h < 1.13`

"**profile**" : 5 -- The profile ID for longitudinally piecewise beam with Twiss parameters and m=2 mode achieved using a phi-dependent wall/trench around a circular plateau. Each beam particle has the same charge.

"**evolution**" : logical -- If it is true, the code will push the beam particles every time step.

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


"**diag**" : session array(*), optional -- For the beam, we have three examples for the diagnostic session:

...
