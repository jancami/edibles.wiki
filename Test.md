# Testing:

We design some explicit test for check all part of the edibles spectrum object. 

### Voigt fitting 1:
For testing the Voigt fitting fist we create a single Voigt profile of NaI line at 5890A with the R=80,000 with the following parameters:

  `column density = 12.34`

  `Doppler parameter = 3.47`

  `continuum = 1.0`

  `error = 0`


  The goal of this test is checking the accuracy of returned model parameters while the error on data os zero.

### Voigt fitting 2:
This test exactly takes the test 1 parameters, however, we add the error on the intensity with a Gaussian distribution of width 0.05 of normalized intensity.

### Voigt fitting 3:
This test is similar to test 2, but we take the following function as the continuum

`continuum = 0.005 * wavelength + 0.002`

### Voigt fitting 4:
This test is similar to test 3, however, we change the R=10,000

### Voigt fitting 5:
This test is similar to test 3, with fixed delta_lambda = 0.08 A.

### Voigt fitting 6:
This test is similar to test 3, with a nonlinear wavelength grid.