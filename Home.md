Welcome to the Heat-Flux-Autocorrelation-Using-OpenCoarrays-Parallel-Processing wiki!

This code is an addition to the [Green Kubo Method for Calculating Thermal Conductivity](https://github.com/erny123/MD-GreenKubo-Thermal-Conductivity)

The Green Kubo fluctuation dissipation method for calculating thermal conductivity requires long correlation times depending on the thermal conductivity of the material (for materials with large thermal conductivity like Diamond, extremely long correlation times are needed (10 ns or more))

The Green Kubo formula for thermal conductivity is:

<img src="https://latex.codecogs.com/png.latex?\dpi{120}&space;\kappa&space;=&space;\frac{V}{k_B&space;T^2}&space;\int_0^\infty&space;\langle&space;J_x(0)&space;J_x(t)&space;\rangle&space;\,&space;\mathrm{d}&space;t&space;=&space;\frac{V}{3&space;k_B&space;T^2}&space;\int_0^\infty&space;\langle&space;\mathbf{J}(0)&space;\cdot&space;\mathbf{J}(t)&space;\rangle&space;\,&space;\mathrm{d}t" title="\kappa = \frac{V}{k_B T^2} \int_0^\infty \langle J_x(0) J_x(t) \rangle \, \mathrm{d} t = \frac{V}{3 k_B T^2} \int_0^\infty \langle \mathbf{J}(0) \cdot \mathbf{J}(t) \rangle \, \mathrm{d}t" />

Where the heat current autocorrelation function is:

<img src="https://latex.codecogs.com/png.latex?\dpi{120}&space;A_{corr}(t)&space;=&space;\langle&space;J_x(0)&space;J_x(t)&space;\rangle&space;\,&space;=&space;\frac{1}{(n&space;-&space;\tau)\sigma^2&space;}&space;\sum&space;\limits&space;_{t=1}&space;^{n-\tau}&space;(J_x(t)&space;-&space;\mu)\bullet(J_x(t&plus;\tau)&space;-&space;\mu)" title="A_{corr}(t) = \langle J_x(0) J_x(t) \rangle \, = \frac{1}{(n - \tau)\sigma^2 } \sum \limits _{t=1} ^{n-\tau} (J_x(t) - \mu)\bullet(J_x(t+\tau) - \mu)" />


Where <img src="https://latex.codecogs.com/png.latex?\dpi{120}&space;\mu&space;=&space;\bar{J_x}" title="\mu = \bar{J_x}" /> 

and <img src="https://latex.codecogs.com/png.latex?\dpi{120}&space;\sigma^2&space;=&space;var(J_x)" title="\sigma^2 = var(J_x)" />

For high thermal conductivity materials like Diamond (3,000 W/(m*K)) the autocorrelation function needs to be spread to more than 10 ns to get accurate results. Using a time step of 0.001 ps in LAMMPS, this requires 10,000,000 data points. On my jupyter notebook using numpy autocorrelation function took many hours. This defeats the purpose because LAMMPS itself has an autocorrelation function calculator which is extremely slow also. 

Therefore, the purpose of this code is to speed this up using parallel processing with [OpenCoarrays](http://www.opencoarrays.org/). OpenCoarrays uses MPI to access the computing power of multiple cores. 
OpenCoarrays is utilized in Fortran90 and was successful at reducing the computation time of the heat current autocorrelation function which is then used and inputted into the jupyter notebook (in this repository) to calculate the thermal conductivity of diamond. 
This was tested on HPC3 cluster of UC Irvine on 40 cores/single node. For a total of 20,000,000 time steps (20ns) total run time was around 30 minutes (as opposed to numpy autocorrelation function with a single core of 4 hours). 

