All results from SAGA are in S.I. units. 
Therefore magnetic fields are in Tesla, distances in meters and density in kg/m^3.

The conversion between RAMSES simulation units and S.I. units are done on the fly, by providing these parameters to the LocalProperties class:

```
saga::LocalProperties *lp = new saga::LocalProperties();
*lp = amr->getLocalPropertiesFromIndex(i);
lp->convertUnits(convLength, convDensity, convMagneticField);
Bx = lp->getBx();
By = lp->getBy();
Bz = lp->getBz();
Bt = lp->getBtot();
rho = lp->getDensity();
std::cout <<  "magnetic field components (Bx, By, Bz) [T] = " << Bx << "  " << By << "  " << Bz << std::endl;
std::cout <<  "density [kg/m**3]= " << rho << std::endl;
```