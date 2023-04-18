The following steps are tested under Ubuntu 22.04

## Step 1: install prerequisite packages

	sudo apt install build-essentials
	sudo apt install gcc g++ gfortran mpich
	sudo apt install libblas-dev liblapack-dev

## Step 2: install PETSc

Download PETSc-3.5.4 from here:
http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-3.5.4.tar.gz

Unzip the package, and compile PETSc,

	./configure --download-fblaslapack --download-mumps
	make

Follow the instructions, and make sure the system can find the PETSc installation path

	echo $PETSC_DIR

## Step 3: install PHG

Enter the PHGISM directory, and do

	./configure --disable-shared

PHG will just find out the PETSc and MUMPS package. Then type

	make

We will get a PHG static library file.

## Step 4: install PHGISM

Enter the ice-sheet folder, and type

	make

The "ins-flow" in the folder is the executable file we want to use.
