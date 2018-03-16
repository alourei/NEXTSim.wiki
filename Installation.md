# Installation
The following page provides information about how to install NEXTSim on a new system. This guide will cover installation of ROOT, Geant4,  and the NEXTSim software itself. So far system has been tested with MacOS Sierra (10.12),but it should be easy to port it to any Linux/Unix environment. Both  ROOT and Geant 4 can be downloaded from their corresponding webpages
* [Geant4](https://geant4.web.cern.ch/geant4/support/download.shtml)
* [ROOT](https://root.cern.ch/downloading-root)

## Installing Geant 4

## Installing ROOT

## Installing NEXTSim

### Getting the source

    $git clone https://github.com/alourei/NEXTSim
    
will clone the GitHub repository to your computer and will create the  NEXTSim folder

### Compiling
 Create the build directory and change to it
    
    $mkdir NEXTSim-build
    $cd NEXTSim-build
   
Generate the Makefile using cMake

    $cmake -DGeant4_DIR </pathToGeant4Instalation/lib/Geant<version>> </pathToNEXTsimSource>

Compile the code

    $make
