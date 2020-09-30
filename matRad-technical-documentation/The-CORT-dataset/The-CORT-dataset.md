The matRad release includes five patient datasets. Consequently everybody can start treatment planning out of the box without the need for own data. Besides a simple box phantom, matRad also features the four data sets that have been published as the [CORT dataset](http://dx.doi.org/10.1186/2047-217X-3-37). 

The [CORT dataset](http://dx.doi.org/10.1186/2047-217X-3-37) (_common optimization for radiation therapy_) is an open dataset intended to be used by researchers when developing and contrasting radiation treatment planning optimization algorithms. It is comprised of datasets for a prostate case, a liver case, a head and neck case, and a standard IMRT phantom (TG119). In matRad these datasets are already imported and ready to be loaded as matlab native *.mat files.

If you wish to take a look at the original data you can find it [here](http://dx.doi.org/10.5524/100110).  
The dataset contains the original Digital Imaging and Communications in Medicine (DICOM) computed tomography (CT) scan, as well as the DICOM structure file. In addition the dose-influence matrix from a variety of beam/couch angle pairs is provided for each case.

Besides the pre-configured patient data sets, matRad also features a [DICOM import](The-dicom-import).