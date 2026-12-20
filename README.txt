PWO RELATIVISTIC ORBIT LABORATORY — ANVESHAN BUILD

RUN LOCALLY
1. Open index.html in a modern browser (Chrome, Edge, Firefox, Safari).
2. No installation, server, internet connection, API key or external JavaScript library is required.
3. Select a preset or adjust the parameters, then press Run experiment.
4. Drag the 3D scene to rotate; scroll/pinch to zoom; use Animate orbit to move the particle.
5. Export CSV to save sampled trajectory and numerical diagnostics.

PUBLISH ON GITHUB PAGES
1. Create a public GitHub repository.
2. Upload index.html to the repository root (README.txt is optional).
3. Open Settings > Pages.
4. Under Build and deployment, select Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for deployment and open the Pages URL displayed there.

SCIENTIFIC SCOPE
- Implemented dynamics: equatorial timelike Schwarzschild geodesics, in x=r/M, s=tau/M and ell=L/M.
- Spherical coordinate rotation inclines the displayed orbital plane; this is a coordinate view, not a new force or disk interaction.
- Disk is visual only. No accretion-disk hydrodynamics, MHD, radiation, viscosity, drag, self-gravity or planet-disk interaction is solved.
- Observable is evaluated with a finite prime cutoff. The half-cutoff comparison is a local diagnostic, not proof of uniform convergence.
- Energy drift is a numerical integration diagnostic.
- Kerr examples are reported as exploratory tests in the research notes; this build does not integrate Kerr geodesics.
- General Kerr, non-geodesic dynamics, complete trajectory identification, disk interaction, optimal parameter selection and uniform large-radius accuracy remain incomplete/open.

MODEL
O(N)=exp(sum over primes p<=Pmax of exp(-lambda*p/N)*p^(-beta)*[ln(1+N/p)]^alpha)
N=r/M; alpha>0, beta>1, lambda>0.

Schwarzschild, G=c=1:
d2x/ds2=-1/x^2+ell^2/x^3-3ell^2/x^4
dphi/ds=ell/x^2
E^2=(1-2/x)*(1+u^2+ell^2/x^2)

Research demonstration only; not an accretion-disk simulation, observational instrument or validated astrophysical prediction. Archive exact settings and outputs before reporting new numerical results.
