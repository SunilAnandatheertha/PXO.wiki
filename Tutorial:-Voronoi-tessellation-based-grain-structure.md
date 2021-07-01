All parameters to be changed in `VTGS_V1.m`. Necessary files are 
1. `VTGS_V1.m`: Parameters to be changed in this are next to each image in the figures below. Choose either `type = 'random';`, `type = 'rect_hex';` OR `type = 'hex';`.
2. `make_hex_grain_structure_v2.m`. NO change needed.
3. `VoronoiLimit.m`. NO change needed.

* Voronoi tessellation over a random lattice: Grains of random geometry
1. STEP 1: `open VTGS_V1.m`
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
1. STEP 1: `open VTGS_V1.m`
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
1. STEP 1: `open VTGS_V1.m`
2. STEP 2: Set `type = 'hex;'
3. STEP 3: Set the following:
```
x_lim = 5;
y_lim = 10;
h_dist = 1;
v_dist_factor = 1;
```
to values as indicated [HERE](https://github.com/SunilAnandatheertha/PXO/wiki/Voronoi-tessellation#hexagonal-grains)

* Voronoi tessellation over a rectangular-triangular mixed lattice
1. STEP 1: `open VTGS_V1.m`
2. STEP 2: Set `type = 'rect_hex;'
3. STEP 3: Set the following:
```
startx   = 0;
starty   = 0;
lengthx  = 5;
lengthy  = 5;
        
incr_i = 1.0;
incr_i_fac = 0.25;
incr_j = 1.0;
incr_j_fac = 0.5;

bs_ext = [1.0 1.0;
          4.0 0.0;
          5.0 4.0;
          1.5 2.0;
          1.0 1.0];
```

to values as indicated [HERE](https://github.com/SunilAnandatheertha/PXO/wiki/Voronoi-tessellation#grains-generated-on-a-triangular-rectangular-interweived-lattice). NOTE: `bs_ext` may be used as provided above or as following, in which case, a rectangular domain will be used!

```
bs_ext = [startx         starty;
          startx+lengthx starty;
          startx+lengthx starty+lengthy;
          startx         starty+lengthy;
          startx         starty];
```