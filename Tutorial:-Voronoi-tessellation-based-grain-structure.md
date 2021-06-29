All parameters to be changed in `voronoigrainstructure_new.m`. Necessary files are 
1. `voronoigrainstructure_new.m`: Parameters to be changed in this are next to each image in the figures below. Choose either `type = 'random';` OR `type = 'hex';`.
2. `make_hex_grain_structure_v2.m`
3. `VoronoiLimit.m`

* Voronoi tessellation over a random lattice: Grains of random geometry
1. STEP 1: `open voronoigrainstructure_new.m`
2. STEP 2: Set `type = 'random';` under `case random`
3. STEP 3: Set the following:
```
startx  = 0;
starty  = 0;
lengthx = 5;
widthy  = 5;
Nopoints_i = 10;
Nopoints_j = 10;
xscale = 1.0; % not equal to zero
yscale = 1.0; % not equal to zero
origshiftx = +0.0;
origshifty = +0.0;
```
to values as indicated [HERE](https://github.com/SunilAnandatheertha/PXO/wiki/Voronoi-tessellation#random-grains)

* Voronoi tessellation over a rectangular lattice: Rectangular grains
1. STEP 1: `open voronoigrainstructure_new.m`
2. STEP 2: Set `type = 'rect;'
3. STEP 3: Set the following:
```
startx  = 0;
starty  = 0;
lengthx = 5;
widthy  = 5;
incr_i = 0.5;
incr_j = 0.5;
```

* Voronoi tessellation over a triangular lattice: Hexagonal grains
1. STEP 1: `open voronoigrainstructure_new.m`
2. STEP 2: Set `type = 'hex;'
3. STEP 3: Set the following:
```
x_lim = 5;
y_lim = 10;
h_dist = 1;
v_dist_factor = 1;
```
to values as indicated [HERE](https://github.com/SunilAnandatheertha/PXO/wiki/Voronoi-tessellation#hexagonal-grains)