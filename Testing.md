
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

### Add test for chi-square and uncertainties on parameters. 
### error estimation:
In this test, we run the test 3 for 100 times and return the error estimation for all returned parameters.

### multi-component Voigt fitting 1:
In this test, we added the following component to test 3 to check the multi-component Voigt fitting of edibles package

  `column density = 11.17`

  `Doppler parameter = 4.13`

Need a test for widely separated lines; slightly blended lines and overlapping lines. Routine should decide on number of components automatically. 

### multi-component Voigt fitting 2:
In this test, we want to check the modeling of multi-transition of the same line simultaneously. Therefore add the NaI D line at 5896 A with to the component of test 3.

Simple test: use all 4 lines for a single cloud Na line. 
Ultimate test: use all 4 lines for a multi-cloud line of sight. 


### Dataset 1:
Single Voigt profile

Test 1

Error can be added for test 2

Error and a continuum can be added for test 3

`lambda_c = 5890A`

`R = 80,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 1.0`

`error = 0`

### Dataset 2:
Single Voigt profile

Test 4

`lambda_c = 5890A`

`R = 10,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

### Dataset 3:
Single Voigt profile

Test 5

`lambda_c = 5890A`

`delta_lambda = 0.08A` (linear)

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

### Dataset 4:
Single Voigt profile

Test 6

`lambda_c = 5890A`

`delta_lambda = non-linear/non-uniform`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

### Dataset 5:
Two Voigt profiles (overlapping)

Multi-test 1.1

* profile 1

`lambda_c = 5890A`

`R = 80,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

* profile 2 

`lambda_c = 5980.15A`

`R = 80,000`

`column density = 11.17`

`Doppler parameter = 4.13`

`error = Gaussian distribution of width 0.05 of normalized intensity`

### Dataset 6:
Two Voigt profiles (medium)

Multi-test 1.2

* profile 1

`lambda_c = 5890A`

`R = 80,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

* profile 2 

`lambda_c = 5980.28A`

`R = 80,000`

`column density = 11.17`

`Doppler parameter = 4.13`

`error = Gaussian distribution of width 0.05 of normalized intensity`

### Dataset 7:
Two Voigt profiles (far)

Multi-test 1.3

* profile 1

`lambda_c = 5890A`

`R = 80,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

* profile 2 

`lambda_c = 5982A`

`R = 80,000`

`column density = 11.17`

`Doppler parameter = 4.13`

`error = Gaussian distribution of width 0.05 of normalized intensity`

### Dataset 8:
Two(+) Voigt profiles (Na lines)

Multi-test 2

* profile 1

`lambda_c = 5890A`

`R = 80,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`continuum = 0.005 * wavelength + 0.002`

`error = Gaussian distribution of width 0.05 of normalized intensity`

* profile 2(+) (changing lambda_c only)

`lambda_c = 5896A`

`R = 80,000`

`column density = 12.34`

`Doppler parameter = 3.47`

`error = Gaussian distribution of width 0.05 of normalized intensity`



