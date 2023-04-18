# a very simple (slab) geometry

## Step 1: generate a 2D (plan-view) glacier mesh

  octave get_simple_geo_poly.m

This will give us a file called mesh.poly
We then run the following command

  ./mesh_init -f mesh.poly

Then, several mesh files input.1.* are produced, and we can make a uniform z (0, 1) 3D mesh by

  ./triangle2prism input.1 layers/layers5.N.dat

where the layers5.N.dat is a vertical layering file which can be found in the directory layers.
This finally give us a meshing file, mesh.nc, and we can use it for model runs.

In this case, the mesh is 10 km long and 10 km wide.

## Step 2: build ice geometry

  ./build_simple_geometry.py -o simpleGeo.nc

At this step, we will have an ice slab with a thickness of 1000 m and a slope of 0.1
During the model run, PHGISM will use mesh.nc and simpleGeo.nc to construct the 3D glacier model domain.

## Step 3: run the model

Put mesh.nc, simpleGeo.nc and the exe file ins-flow into the run_dir, and then do

  mpirun -n 4 ./ins-flow

The model will automatically read the parameter setting file ins-flow.options.