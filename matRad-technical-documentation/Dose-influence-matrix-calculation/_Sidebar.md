[**Home**](Home)>[**Technical Documentation**](matRad-technical-documentation)>[**Dose influence matrix calculation**](Dose-influence-matrix-calculation)

- [About matRad](about-matRad)
- [Setting up matRad](Setting-up-matRad)
- [**Technical Documentation**](matRad-technical-documentation)	
	- [Set treatment plan parameters](Set-treatment-plan-parameters)
	- [**Dose influence matrix calculation**](Dose-influence-matrix-calculation)
		- [Steering information](#stfInfo)
			- [Ray and bixel concept](#rayBixelConcept)
		- [Dose influence data](#doseInfData)
			- [Ray casting](#rayCasting)
			- [Photons](#photons)
				- [Dose calculation algorithm](#photonDoseCalc)
				- [Base data](#photonBaseData)
				- [Approximations](#photonApprox)
				- [Computational bottlenecks](#photonCompBottlenecks)
			- [Particles](#particles)
				- [Dose calculation algorithm](#particleDoseCalc)
				- [&#945;- and &#946;-matrix pre-computations](#particleAlphaBeta)
				- [Base data](#particleBaseData)
				- [Approximations](#particleApprox)
				- [Computational bottlenecks](#particleCompBottlenecks)
	- [Fluence optimization](Fluence-optimization)
	- [Visualization](Visualization)		
	- [Additional information:](matRad-technical-documentation#addInfo)
		- [Scientific publications covering matRad](matRad-publications)
		- [matRad coordinate system](The-matRad-coordinate-system)
		- [The CORT dataset](The-CORT-dataset)
  	- [Variables:](matRad-technical-documentation#variables)
		- [Treatment plan information (pln-struct)](The-pln\-struct)
		- [CT-data (ct-struct)](The-ct\-struct)
		- [Structure sets, inverse planning objectives, and other meta-information (cst-cell)](The-cst-cell)
		- [Steering information (stf-struct)](The-stf-struct)
		- [Dose influence data (dij-struct)](The-dij\-struct)
		- [Resulting dose distribution(ResultGUI-struct)](The-result\-struct)

**Useful resources**  


- [ [[https://rawgit.com/wiki/e0404/matRad/images/matrad_blank.svg | height = 12px]]-website][1]
- [[FAQ]] 

[1]: https://e0404.github.io/matRad/

