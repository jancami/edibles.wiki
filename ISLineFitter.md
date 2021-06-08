Workflow: 
1. Initialization: user passes on wavelength, flux, uncertainties.
2. User specifies: what element/line to fit, optional: (velocity) resolution (default: from wave array), number of anchor points for continuum (def: 4). 
3. Fitting steps: 
    1. Create basic model for element/lines; initial v_rad from correlation. 
    2. Create model: v_rad, b (def: 1.0), N (def: 1e12?) figure out good amount to produce 30% absorption (based on N*f). Continuum. 
    3. Run LMFIT. 
    4. Add component
    5. After second run: compare chi-square + Bayesian criterion to determine when to stop adding components. 

