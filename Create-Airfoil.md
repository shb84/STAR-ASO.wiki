This page provides instructions for creating and running an airfoil in Star-CCM+ from scratch. This is your starting point to create the "Airfoil.sim" file required by the other packages. 

**NOTE:** _Currently, STAR-ASO can only create 2D airfoil simulations from scratch. For 3D geometries, simulations have to be created manually. Click [[here | Simulation-File-Requirements]] for requirements and guidelines._

![Create](Create.png)


# Assumptions

The airfoil is created under the following assumptions: 

* 2D flow 
* Steady-state
* Euler _or_ fully turbulent RANS with K-Omega SST (Menter) 

The boundary conditions are: 

* FarField boundary set to "Freestream" 
* Airfoil boundary set to "wall" (i.e. "no-slip" if RANS or "slip" if Euler) 

# Package Contents

The package contains the following inputs:  

* AirfoilXYZ.csv -- a CSV file containing the airfoil XYZ coordinates 
* ControlPointXYZ.csv -- a CSV file containing the control point XYZ coordinates 
* CreateAndRunAirfoil.java -- a Java macro containing instructions for STAR-CCM+ 
* SubmitJob.pbs -- a PBS script containing instructions for the cluster

It will create the following output: 

* Airfoil.sim -- an simulation file containing the newly created airfoil simulation  

# Step-by-Step Procedure 

## 1. Specify airfoil coordinates in the file "AirfoilXYZ.csv"

Airfoil coordinates start at the Trailing Edge (TE) and work counter-clockwise, passing through the Leading Edge (LE), and ending back at the TE. See figure below for help. 

![AirfoilXYZ](AirfoilXYZ.png)

## 2. Specify control point coordinates

Control points are used for shape optimization. Star-CCM+ uses a Free-Form Deformation (FFD) approach to morph the airfoil, as shown in the figure below, and the XYZ coordinates of the control points are the design variables. Obviously, for an airfoil, only X and Y are relevant. Also, the initial (dX, dY, dZ) should all be zero.  

**Note**: _Even if you are not planning to do optimization, you must specify control points. The script that creates the simulation expects it. Use the default values in "ControlPointXYZ.csv" if unsure._  

![ControlPointXYZ](ControlPointXYZ.png)

## 3. Specify user inputs in macro 

You will create the airfoil by running the macro "CreateAndRunAirfoil.java". However, before you do so, you must specify flight conditions and, optionally, mesh settings, CFL number, stopping criteria, etc. To do so, open the file "CreateAndRunAirfoil.java" in your favorite editor (_e.g._ [Notepad++](https://notepad-plus-plus.org/)) and modify user input section as indicated in the picture below.  

**Note**: _It is recommended to use [[adaptive meshing|Adapt Mesh]], so don't worry too much about mesh settings here. They just need to be reasonable and the defaults are probably fine._

    // ----------------------- USER INPUTS START HERE --------------------------
    private void readUserInputs(){
        // - Local class variables - 
        airfoilCoordinatesCSVFile = "AirfoilXYZ.csv"; // <-- optional (no need unless you modified the CSV file name)
        controlPointCSVFile = "ControlPointXYZ.csv";  // <-- optional (no need unless you modified the CSV file name)
        isInviscid = false;                           // <-- required (false = RANS, true = Euler) 
        numberOfPrimalSteps = 2000;                   // <-- required (the primal solver will run for this many steps)
        numberOfAdjointSteps = 2000;                  // <-- required (the adjoint solver will run for this many steps)
        // - Names - 
        airfoil.setAirfoilPartName("Airfoil");        // <-- optional (no need unless you manually modified the sim file)
        airfoil.setFarfieldPartName("Farfield");      // <-- optional (no need unless you manually modified the sim file)
        airfoil.setDomainPartName("Domain");          // <-- optional (no need unless you manually modified the sim file)
        airfoil.setFluidRegionName("Fluid");          // <-- optional (no need unless you manually modified the sim file)
        // - Mesh controls - 
        airfoil.setAirfoilMinimumSurfaceSize(0.0001); // m       <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setAirfoilTargetSurfaceSize( 0.01); // m         <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setFarfieldMinimumSurfaceSize(2.5); // m         <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setFarfieldTargetSurfaceSize(100.); // m         <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setTrailingEdgeMinimumSurfaceSize(0.0001); // m  <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setTrailingEdgeTargetSurfaceSize(0.002); // m    <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setAirfoilNumberPrismLayers(20); //              <-- optional (leave at default if you plan to adapt mesh) 
        airfoil.setAirfoilPrismWallThickness(0.000005); // m     <-- optional (leave at default if you plan to adapt mesh)
        airfoil.setAirfoilPrismTotalThickness(0.01); // m        <-- optional (leave at default if you plan to adapt mesh)
        // - Flight conditions - 
        airfoil.setReferencePressure(101325.0); // Pa            <-- required (set this to ambient pressure)
        airfoil.setFreestreamMachNumber(0.725); //               <-- required
        airfoil.setFreeStreamViscosity(0.0000458); // Pa-s       <-- required
        airfoil.setFreestreamSpeedOfSound(347.0); // m/s         <-- required
        airfoil.setFreestreamGaugePressure(0.0); // Pa           <-- required (set this to 0.0, P = Pref + dP)
        airfoil.setFreestreamTemperature(300.0); // K            <-- required
        airfoil.setFreestreamDensity(1.177); // kg/m3            <-- required
        airfoil.setAngleOfAttack(2.92); // deg                   <-- required
        // - Solver - 
        airfoil.setPrimalCFL(10.0); //             <-- optional (lower the CFL if you're having trouble converging)
        airfoil.setAdjointCFL(25.0); //            <-- optional (lower the CFL if you're having trouble converging)
        // - Reports - 
        airfoil.setMomentOrigin(0.25);             <-- optional (specifies point about which moment is calculated) 
    }
    // ----------------------- USER INPUTS END HERE ----------------------------

## 4. Run the macro


You can now run the macro locally on your desktop or remotely on a cluster, but first make sure you've properly followed the [[installation]] guidelines. 

### 4.1 Running Locally from the Command Line

The working director {dir} should now contain the following files: 

* AirfoilXYZ.csv  
* ControlPointXYZ.csv  
* CreateAndRunAirfoil.java  

To run locally on your desktop, open a terminal and type the following at the command lines: 

    cd {dir}
    starccm+ -cpubind -rsh ssh -podkey {pod} -licpath {lic} -power -np {np} -batch {macro} -new {sim}

where you should replace {...} with proper values. For example, on my local windows system: 

    {dir}   = C:\Users\SHB\PycharmProjects\StarASO_Examples\RAE2822-Create-Example
    {pod}   = <my-podkey-number>
    {lic}   = 1999@flex.cd-adapco.com
    {np}    = 12 
    {macro} = CreateAndRunAirfoil.java 
    {sim}   = Airfoil.sim

### 4.2 Running Locally from the GUI

The working directory {dir} should now contain the following files: 

* AirfoilXYZ.csv  
* ControlPointXYZ.csv  
* CreateAndRunAirfoil.java  

To run locally from the GUI: 

1. Create a new simulation (from the GUI) 
2. Save it locally to {dir} and call it Airfoil.sim 
3. Play the macro (press the "play" button in the GUI)  

### 4.3 Running Remotely on the Cluster

**Note**: _These instructions assume you know how to use a cluster. If not, this [guide](https://pace.gatech.edu/sites/default/files/pace_orientation_0.pdf) might help._ 

On the remote cluster, the working directory {dir} should contain the following files: 

* AirfoilXYZ.csv  
* ControlPointXYZ.csv  
* CreateAndRunAirfoil.java  
* ASO_jar 
* SubmitJob.pbs 

To submit a job, just type the following from the command line: 

    qsub SubmitJob.pbs 

The contents of the PBS file should be modified accordingly, but here is an example:  
 
	#!/bin/bash

	# ----------------QSUB Parameters----------------- #
	#PBS -N Enter-Job-Name-Here
	#PBS -l nodes=1:ppn=24
	#PBS -l pmem=8gb
	#PBS -l walltime=24:00:00
	#PBS -q Enter-Queue-Name-Here
	#PBS -j oe
	#PBS -o Job.out

	# ----------------Load Modules-------------------- #
	cd $PBS_O_WORKDIR
	module load starccmplus/12.02.010
	module load impi/5.0.1.035
	module load anaconda3/4.2.0

	# ----------------Print Some Info-------------------- #
	echo Running on host `hostname`
	echo Time is `date`
	echo Directory is `pwd`
	echo This jobs runs on the following processors:
	NODES=`cat $PBS_NODEFILE`
	echo $NODES
	# Compute the number of processors
	NPROCS=`wc -l < $PBS_NODEFILE`
	echo This job has allocated $NPROCS nodes

	# ---------------Execute Script ------------------ #

	starccm+ -podkey <enter-podkey-here> -licpath 1999@flex.cd-adapco.com -mpi intel -power -np $NPROCS -classpath $PBS_O_WORKDIR/ASO_jar -machinefile $PBS_NODEFILE -batch $PBS_O_WORKDIR/CreateAndRunAirfoil.java -new Airfoil.sim > starccm.out

	# ----------------Print end time-------------------- #
	echo Done... Time is `date`

	#####
	# To run interactively, modify the following example command: 
	# qsub -I -X -q asdl -l nodes=1:ppn=24,walltime=2:00:00,pmem=8gb