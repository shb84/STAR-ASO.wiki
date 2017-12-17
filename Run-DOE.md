This page provides instructions for running a DOE of flight conditions given an airfoil shape. Each DOE case can be run using either the baseline mesh _as-is_ or using adaptive mesh refinement to ensure the most accurate solution possible with respect to some functional (_e.g._ CD or CL). Before you start, you should have already [[created | Create-Airfoil]] a baseline simulation. 

![DOE](DOE.png)

# DOE Framework 

The logic to run a batch of DOE cases is implemented in python, which makes calls to STAR-CCM+ whenever a function evaluation is needed, as shown below. This communication is accomplished through the Java API, where Java classes were written in such a way to pass flight condition arguments through the command line. The Java framework can be thought of as a wrapper that allows Python to treat STAR-CCM+ as any regular function call. 

**NOTE:** _This setup assumes that reports called (CD, CL, CM) already exist with the simulation. If you need the DOE to return anything other than (CL, CD, CM), you will have to create the appropriate report(s) in your simulation and modify the function called "parse_value(filename, header)" in the "RunDOE.py" script on your own._

![DOE_Framework](DOE_Framework.png)

# Package Content 

The package contains the following inputs:  

* Simulation.sim -- the simulation you [[previously created | Create-Airfoil]] 
* AdaptMesh.java -- a macro that performs adaptive mesh refinement 
* DOE.csv -- a CSV file containing the DOE cases 
* RunDOE.py -- a python script with logic to run the DOE
* SubmitJob.pbs -- an example PBS script if you wish to run the job on a cluster

It will create the following outputs: 

* case_{id}.log -- a file containing the STAR-CCM+ log for each DOE case {id} = 1,...,N
* case_{id}.sim -- a sim file containing the solution for each DOE case (if isSave = true)
* DOE.csv -- columns for CL, CD, and CM are appended to the input DOE.csv file

# Step-by-Step Procedure

## 1. Create DOE 

In order to create a DOE of flight conditions (Re, M, alpha in degrees), just create a CSV file and, on each row, specify the settings corresponding to the flight condition you'd like to run. Save it!     

**NOTE:** _Reynolds number is not read in directly; you have to specify the corresponding atmospheric properties instead (as shown below). The columns in black are read in, the ones in grey are not. They are just there for convenience. For example, in this case, I created a column called Re to keep track of the Reynolds number corresponding to each flight condition._       

![DOE_CSV](DOE_CSV.PNG)

## 2. Set user inputs  

You can run the DOE cases using one of two scripts: _SetFlightConditionAndRun.java_ or _AdaptMesh.java_. The former simply updates the flight conditions and runs the simulation using the baseline mesh settings defined in the simulation. The latter, not only updates the flight conditions but adaptively refines the mesh in order to improve the prediction. It takes longer, but it's more accurate.   

### Option 1: Run Using Baseline Mesh 
In the Java macro called SetFlightConditionAndRun.java, fill out the user input section: 

    // ----------------------- USER INPUTS START HERE --------------------------
    private void setUserInputs(){
        // - Flags -
        isGenerateMesh = false; // <-- optional (use if mesh is large; let meshing occur on cluster to reduce size of file upload)  
        isRunAdjoint = false;   // <-- optional (can't think of why you'd want to run the adjoint for a DOE, but the option is available)  
        isSave = true;          // <-- optional (this will save each DOE simulation at the cost of large storage requirements)
        isWarmStart = true;     // <-- optional (helps converge the adjoint if you decide to run it) 
        isFlow2D = true;        // <-- required (you must specify if the simulation is 2D or 3D) 
        // - Names -
        fluidRegionName = "Fluid";                  // <-- required (this must correspond to the region name in the simulation) 
        freestreamBoundaryName = "Domain.Farfield"; // <-- required (this must correspond to the freestream boundary as it will be used to set flight conditions) 
        PhysicsContinuumName = "Physics";           // <-- required (this must correspond to the continuum name associated with the region) 
        // - Solver -
        numberPrimalSteps  = 2000;           // <-- required (specify how max number of iterations to run primal solver) 
        numberAdjointSteps = 2000;           // <-- optional (only needed if isRunAdjoint = True) 
        number1stOrderGMRESAdjointSteps = 50;// <-- optional (only needed if isWarmStart = True) 
        number2ndOrderGMRESAdjointSteps = 50;// <-- optional (only needed if isWarmStart = True) 
        cfd.solver.setPrimalCFL(5.0);        // <-- optional (specify the Courant number to run primal) 
        cfd.solver.setAdjointCFL(10.0);      // <-- optional (specify the Courant number to run adjoint) 
        // - Flight conditions - (overwritten by command line inputs)
        cfd.flightCondition.setDragCoefficientReportName("CD");                  // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setLiftCoefficientReportName("CL");                  // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setEulerFlag(false);                                 // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setReferencePressure(101325.0); // Pa                // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setMachNumber(0.725);                                // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setFreestreamDynamicViscosity(0.0000458); // Pa-s    // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setFreestreamSpeedOfSound(347.0); // m/s             // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setFreestreamGaugePressure(0.0); // Pa               // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setFreestreamTemperature(300.0); // K                // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setFreestreamDensity(1.177); // kg/m3                // <-- ignore (overwritten by DOE) 
        cfd.flightCondition.setAngleOfAttack(2.31); // deg                       // <-- ignore (overwritten by DOE) 
    }
    // ----------------------- USER INPUTS END HERE ----------------------------

### Option 2: Run Using Adaptive Mesh Refinement
In the Java macro called AdaptMesh.java, fill out the user input section: 

     // ----------------------- USER INPUTS START HERE --------------------------
    private void setUserInputs(){
        isSave = true;                         // <-- optional (false = don't save simulation after it is run, true = save)
        isWarmStart = true;                    // <-- optional (false = use sim file settings, true = use 1st order adjoint followed by 2nd order)
        // - Solver - 
        numberPrimalSteps  = 2000;             // <-- required (number of iterations for which to run primal solver) 
        numberAdjointSteps = 2000;             // <-- required (if isWarmStart = False)  
        number1stOrderGMRESAdjointSteps = 25;  // <-- required (if isWarmStart = True) 
        number2ndOrderGMRESAdjointSteps = 25;  // <-- required (if isWarmStart = True)  
        adapt.setPrimalCFL(10.0);              // <-- required (CFL number to use for primal solver)
        adapt.setAdjointCFL(50.0);             // <-- required (set to high value if GMRES is being used; low otherwise)
        // - Mesh Adaptation - 
        numberAdapationLevels = 3;             // <-- required (number of adaptation levels desired; usually 2 - 4) 
        adapt.setAdaptMaxSizeChange(4.0);      // <-- required (max allowed cell size change between 2 adaptation levels)
        adapt.setAdaptTargetError(0.0005);     // <-- required (cell won't be refined if error per cell is less than this)
        // - Tell MeshAdaption object where to find these simulation objects - 
        adapt.setAdaptiveMeshCostFunctionName("CD");         // <-- required (adapt with respect to what? e.g. CL or CD)
        adapt.setAdaptiveMeshCostFunctionReportName("CD");   // <-- required (name of report linked with adjoint cost fun)
        adapt.setFluidRegionName("Fluid");                   // <-- optional (only modify if you manually changed the sim file) 
        adapt.setMeshOperationNameName("Automated Mesh");    // <-- optional (only modify if you manually changed the sim file) 
        adapt.setMeshRefinementTableName("Mesh Refinement"); // <-- optional (name to use for the mesh refinement table)
    }
    // ----------------------- USER INPUTS END HERE ----------------------------

## 3. Launch DOE

You can now run the macro locally on your desktop or remotely on a cluster, but first make sure you've properly followed the [[installation]] guidelines. 

### 3.1 Running Locally from the Command Line

The working directory {dir} should now contain the following files: 

* DOE.csv  
* RunDOE.py  
* AdaptMesh.java  
* Simulation.sim 

To run locally on your desktop, open a terminal and type the following at the command lines: 

    cd {dir}
    python RunDOE.py -pwd {dir} -N {np} -sim {sim} -doe {doe} -macro {macro} -pod {pod} -lic {lic}

where you should replace {...} with proper values. For example, on my local windows system: 

    {dir}   = "C:\Users\SHB\Desktop\StarFoil_Examples\RAE2822(DOE)"
    {np}    = number of cpus (e.g. 12) 
    {sim}   = Airfoil.sim 
    {doe}   = "C:\Users\SHB\Desktop\StarFoil_Examples\RAE2822(DOE)\DOE.csv"
    {macro} = "C:\Users\SHB\Desktop\StarFoil_Examples\RAE2822(DOE)\AdaptMesh.java" 
    {pod}   = <my-podkey-number>
    {lic}   = 1999@flex.cd-adapco.com

### 3.2 Running Remotely on the Cluster

**Note**: _These instructions assume you know how to use a cluster. If not, this [guide](https://pace.gatech.edu/sites/default/files/pace_orientation_0.pdf) might help._ 

On the remote cluster, the working directory {dir} should contain the following files: 

* DOE.csv  
* RunDOE.py  
* AdaptMesh.java  
* Simulation.sim 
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

	python -u RunDOE.py -hpc -nodes $PBS_NODEFILE -pwd $PBS_O_WORKDIR  -N $NPROCS -jar $PBS_O_WORKDIR/ASO_jar -sim $PBS_O_WORKDIR/Airfoil.sim -doe $PBS_O_WORKDIR/DOE.csv -macro $PBS_O_WORKDIR/AdaptMesh.java -lic 1999@flex.cd-adapco.com -pod <my-pod-key>

	# ----------------Print end time-------------------- #
	echo Done... Time is `date`

	#####
	# To run interactively, modify the following example command: 
	# qsub -I -X -q asdl -l nodes=1:ppn=24,walltime=2:00:00,pmem=8gb