The [LBSim](http://www.lbsim.com.br) is an open source project for the simulation of fluid dynamics problems using the lattice Boltzmann method (LBM). It has many applications, including multiphase flows, thermal coupling, microfluidics, among others. This software has been developed by [Fabio Sussumu Komori](http://lattes.cnpq.br/0542751077801229), from the [Software Development Center](http://www.usp.br/nds) - [University of Sao Paulo](http://www.usp.br), under the supervision of [Prof. Marcelo N. P. Carreno](http://lattes.cnpq.br/4009903826707889).

The source code is now open and we hope the contribution of the community in order to improve the program. The developed software has already a series of interesting applications and features, which can be used by many researchers around the world.

The project is built using the [Qt framework](http://qt-project.org), supporting versions 4 and 5. The source code is organized according to the following instructions:

* **model**: classes for the simulation using LBM
  * **inputoutput**
  * **latticeboltzmann**
    * **latticeboltzmann/boundary**
    * **latticeboltzmann/deposition**
    * **latticeboltzmann/extra**
    * **latticeboltzmann/force**
    * **latticeboltzmann/interpolation**
    * **latticeboltzmann/moving**
    * **latticeboltzmann/multi**
    * **latticeboltzmann/passivescalar**
    * **latticeboltzmann/physical**
    * **latticeboltzmann/shallow**
    * **latticeboltzmann/streamline**
    * **latticeboltzmann/thermal**
  * **listener**
  * **math**
  * **util**
* **qwt**: source code of the [Qwt project](http://qwt.sourceforge.net)
* **view**: classes related to the user interface (main window and dialog boxes)
  * **painter**
  * **util**