## Simple Truss Example ##

In this example we will go over the steps to set up a system identification case for a simple truss case.

This one-dimensional structure is fixed at one end and subjected to a load at the other. The material properties are defined as $\nu = 0.3$, $E = 2.0 \times 10^{11}$ Pa, and $\rho = 7800 \; \frac{\text{kg}}{\text{m}^3}$. The applied load is in the longitudinal direction with a magnitude of $f = 4 \times 10^5 N$. The finite element mesh consists of 10 truss elements.

For this we first create a directory in the `apps` folder

```
cd apps
mkdir truss
```

Next, we set up the CalculiX input file

```
**                          
** Calculix forward problem 
**                          
*NODE,NSET=NALL
1,   0.00000000E+00,   0.00000000E+00,   0.00000000E+00
2,   5.00000000E-01,   0.00000000E+00,   0.00000000E+00
3,   1.00000000E+00,   0.00000000E+00,   0.00000000E+00
4,   1.50000000E+00,   0.00000000E+00,   0.00000000E+00
5,   2.00000000E+00,   0.00000000E+00,   0.00000000E+00
6,   2.50000000E+00,   0.00000000E+00,   0.00000000E+00
7,   3.00000000E+00,   0.00000000E+00,   0.00000000E+00
8,   3.50000000E+00,   0.00000000E+00,   0.00000000E+00
9,   4.00000000E+00,   0.00000000E+00,   0.00000000E+00
10,   4.50000000E+00,   0.00000000E+00,   0.00000000E+00
11,   5.00000000E+00,   0.00000000E+00,   0.00000000E+00
12,   5.50000000E+00,   0.00000000E+00,   0.00000000E+00
13,   6.00000000E+00,   0.00000000E+00,   0.00000000E+00
14,   6.50000000E+00,   0.00000000E+00,   0.00000000E+00
15,   7.00000000E+00,   0.00000000E+00,   0.00000000E+00
16,   7.50000000E+00,   0.00000000E+00,   0.00000000E+00
17,   8.00000000E+00,   0.00000000E+00,   0.00000000E+00
18,   8.50000000E+00,   0.00000000E+00,   0.00000000E+00
19,   9.00000000E+00,   0.00000000E+00,   0.00000000E+00
20,   9.50000000E+00,   0.00000000E+00,   0.00000000E+00
21,   1.00000000E+01,   0.00000000E+00,   0.00000000E+00
*ELEMENT,TYPE=B32R,ELSET=E0
1,1,2,3,
*ELEMENT,TYPE=B32R,ELSET=E1
2,3,4,5,
*ELEMENT,TYPE=B32R,ELSET=E2
3,5,6,7,
*ELEMENT,TYPE=B32R,ELSET=E3
4,7,8,9,
*ELEMENT,TYPE=B32R,ELSET=E4
5,9,10,11,
*ELEMENT,TYPE=B32R,ELSET=E5
6,11,12,13,
*ELEMENT,TYPE=B32R,ELSET=E6
7,13,14,15,
*ELEMENT,TYPE=B32R,ELSET=E7
8,15,16,17,
*ELEMENT,TYPE=B32R,ELSET=E8
9,17,18,19,
*ELEMENT,TYPE=B32R,ELSET=E9
10,19,20,21,
*ELSET,ELSET=EALL
1
2
3
4
5
6
7
8
9
10
*BOUNDARY
1, 1, 6
*MATERIAL,NAME=MAT0
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT1
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT2
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT3
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT4
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT5
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT6
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT7
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT8
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*MATERIAL,NAME=MAT9
*ELASTIC
  2.00000000E+11, 0.3
*DENSITY
  7.80000000E+03
*BEAM SECTION,ELSET=E0,MATERIAL=MAT0,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E1,MATERIAL=MAT1,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E2,MATERIAL=MAT2,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E3,MATERIAL=MAT3,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E4,MATERIAL=MAT4,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E5,MATERIAL=MAT5,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E6,MATERIAL=MAT6,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E7,MATERIAL=MAT7,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E8,MATERIAL=MAT8,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*BEAM SECTION,ELSET=E9,MATERIAL=MAT9,SECTION=RECT
  1.00000000E-01,   1.00000000E-01
  0.00000000E+00,   0.00000000E+00,   1.00000000E+00
*NSET,NSET=LOAD20
21
*STEP
*STATIC
*CLOAD
LOAD20, 1,   4.00000000E+05
LOAD20, 2,   0.00000000E+00
LOAD20, 3,   0.00000000E+00
*NODE PRINT,NSET=NAll
U
*NODE FILE,OUTPUT=3D
U
*END STEP
```

Here, we use beam elements, but truss elements should work the same. It is necessary to copy this fine into `apps/truss/ccx_input/calculix_forward_case0.inp`.

In addition, **Every elements need to have its own ELSET and by its own material**. This is necessary for the code to properly handle each material individually.

Next, we write a PyROL input file
```
<ParameterList name="Inputs">
  <ParameterList name="General">
    <Parameter name="Output Level" type="int" value="1"/>
    <ParameterList name="Secant">
      <Parameter name="Use as Hessian" type="bool" value="true" />
    </ParameterList>
  </ParameterList>
  <ParameterList name="Step">
    <Parameter name="Type" type="string" value="Trust Region" />
    <ParameterList name="Trust Region">
      <Parameter name="Initial Radius"    type="double" value="1.0"          />
      <Parameter name="Subproblem Solver" type="string" value="Truncated CG" />
    </ParameterList>
  </ParameterList>
  <ParameterList name="Status Test">
    <Parameter name="Gradient Tolerance"   type="double" value="1.0e-14" />
    <Parameter name="Step Tolerance"       type="double" value="1.0e-14" />
    <Parameter name="Iteration Limit"      type="int"    value="500"     />
  </ParameterList>
</ParameterList>
```
and we write this one into `apps/truss/pyrol_input.xml`.

Finally, we need a Python script to run the system identification. We define `truss.py` in `apps/truss`.

In this file, we begin by importing the necessary libraries, and adding the path to access the source code

```
import sys
sys.path.append('../../')
from digital_twin import *
from src.model.ccx.ccx_model import *
from src.diagnosis.dt_diagnosis import system_identification
import numpy as np
import os
```

Following that, need three functions: one to set up the sensor locations, another to set up the target case, and the last one will be the main one that will execute the rest.

First, we write `set_sensors`:
```
def set_sensors(model):
    model.set_nsensor(10)
    model.add_sensor_location(0, 1.0, 0.0, 0.0)
    model.add_sensor_location(1, 2.0, 0.0, 0.0)
    model.add_sensor_location(2, 3.0, 0.0, 0.0)
    model.add_sensor_location(3, 4.0, 0.0, 0.0)
    model.add_sensor_location(4, 5.0, 0.0, 0.0)
    model.add_sensor_location(5, 6.0, 0.0, 0.0)
    model.add_sensor_location(6, 7.0, 0.0, 0.0)
    model.add_sensor_location(7, 8.0, 0.0, 0.0)
    model.add_sensor_location(8, 9.0, 0.0, 0.0)
    model.add_sensor_location(9, 10.0, 0.0, 0.0)
```

This function takes the object `model` as input and uses its `set_nsensor` and `add_sensor_location` functions. Here we simply assign all the nodes of the trusses as sensors.

Then, `set_target` is defined
```
def set_target(model):
    strength_factor = np.ones(model.nelem, dtype=np.float64)
    strength_factor[4] = 0.6
    model.target(strength_factor)
```
here we defined a `strength_factor` array and assign it ones everywhere except for the 5th element, where we set it to 0.6. After that, we call the `target` function to set up the synthetic target measurements.

Finally, we define the main routine

```
if __name__ == "__main__":

    os.system('rm -r results')

    dt = digital_twin("truss")

    print(dt)

    input_vars = {'ncase': 1,
                  'nproc_ccx': 1,
                  'nproc_cases': 1,
                  'nsmoothing': 0,
                  'run_type': 'static',
                  'obj_type': 'basic',
                  'ngauss': 0,
                  'nsample': 0,
                  'nrandom': 0,
                  'cvar_beta': 0.0,
                  'risk_lambda': 0.0,
                  'dt': 0.0,
                  'ntime': 1,
                  'gradient_factor': 1.0}
    dt.model = ccx_model(input_vars)

    set_sensors(dt.model)

    set_target(dt.model)

    system_identification(dt.model, pyrol_file="pyrol_input.xml")
```

In this function, we first start by deleting the previous `results` folder for convenience. Then, we define a `digital_twin` object. This object will contain the CalculiX model we want to work with. Afterwards, we initialize this model by calling `ccx_model(input_vars)`. The `input_vars` written here are explicitly shown here, but none of them are necessary, the default values are:
```
        ncase           = input_vars.get('ncase', 1)
        nproc_ccx       = input_vars.get('nproc_ccx', 1)
        nproc_cases     = input_vars.get('nproc_cases', 1)
        nsmoothing      = input_vars.get('nsmoothing', 5)
        do_vtx_morphing = input_vars.get('do_vertex_morphing', False)
        vm_radius       = input_vars.get('vm_radius', 0.0)
        run_type        = input_vars.get('run_type', 'static')
        obj_type        = input_vars.get('obj_type', 'basic')
        ngauss          = input_vars.get('ngauss', 3)
        nsample         = input_vars.get('nsample', 1)
        nrandom         = input_vars.get('nrandom', 0)
        cvar_beta       = input_vars.get('cvar_beta', 0.1)
        risk_lambda     = input_vars.get('risk_lambda', 0.5)
        dt              = input_vars.get('dt', 0.0)
        ntime           = input_vars.get('ntime', 1)
        gradient_factor = input_vars.get('gradient_factor', 1.0)
```

After defining the model, we call the two function we made previously. After that, we are ready to run the `system_identification` function from the `dt_diagnosis` class, we do it using our PyROL input file that we defined previously.

Next, we run it in the `apps/truss` directory:
```
python3 truss.py
```

We get output
```
truss (digital twin)
computing stiffness of element 0
computing stiffness of element 9

Lin-More Trust-Region Method (Type B, Bound Constraints)
  iter  value          gnorm          snorm          delta          #fval     #grad     #hess     #proj     tr_flag   iterCG    flagCG    
  0     5.330043e-08   4.087849e-07   ---            1.000000e+00   1         1         0         2         ---       ---       ---       
  1     5.330029e-08   4.087845e-07   4.087849e-07   2.500000e+00   2         2         22        16        0         10        0         
  2     5.330029e-08   4.087845e-07   8.219914e-01   2.054978e-01   3         2         32        26        2         2         0         
  3     6.332988e-09   3.987189e-08   2.054978e-01   2.054978e-01   4         3         54        39        0         11        0         
  4     5.613797e-09   3.528819e-08   2.162559e-02   5.137446e-01   5         4         60        44        0         3         0         
  5     3.635893e-09   5.152477e-08   1.009578e-01   1.284361e+00   6         5         67        50        0         3         0         
  6     2.706385e-09   3.764865e-08   5.032056e-02   3.210904e+00   7         6         74        54        0         4         0         
  7     1.818205e-09   1.530205e-08   4.790987e-02   8.027259e+00   8         7         86        61        0         7         0         
  8     1.538178e-09   1.363491e-08   2.167962e-02   2.006815e+01   9         8         93        66        0         4         0         
  9     6.061658e-10   2.000002e-08   1.068032e-01   5.017037e+01   10        9         107       73        0         9         0         
  10    4.021725e-10   1.586365e-08   2.938664e-02   1.254259e+02   11        10        114       77        0         4         0         
  11    8.692487e-11   5.137939e-09   7.121635e-02   3.135648e+02   12        11        122       83        0         4         0         
  12    4.155030e-11   3.343893e-09   1.969905e-02   7.839120e+02   13        12        133       89        0         7         0         
  13    2.764944e-11   2.021629e-09   6.811772e-03   1.959780e+03   14        13        155       98        0         14        0         
  14    4.185928e-12   9.067716e-10   1.971545e-02   4.899450e+03   15        14        170       105       0         10        0         
  15    1.415318e-12   5.193594e-10   4.961543e-03   1.224863e+04   16        15        180       111       0         6         0         
  16    2.076054e-14   8.761467e-11   6.599862e-03   3.062156e+04   17        16        186       116       0         3         0         
  17    4.652010e-15   5.634034e-11   4.111989e-04   7.655391e+04   18        17        196       122       0         6         0         
  18    3.167550e-16   1.422111e-11   2.502046e-04   1.913848e+05   19        18        201       127       0         2         0         
  19    1.500047e-18   1.922934e-12   9.063026e-05   4.784619e+05   20        19        217       133       0         11        0         
  20    5.000497e-19   6.839769e-13   1.910794e-06   1.196155e+06   21        20        227       140       0         5         0         
  21    8.535427e-23   0.000000e+00   2.198564e-07   2.990387e+06   22        21        243       147       0         10        0         
Optimization Terminated with Status: Converged
```

The results are available in the `results` folder that is generated by `system_identification`

In `results/target` we can see `calculix_forward_case0.vtk` and `calculix_forward_case0_sensor_diff.vtk`. The first one shows the structure with its displacements and strength factor, and the second one can be opened on top to visualize the sensor locations.

In `results/movie` we can see `forward_case0_iter#.vtk`, `forward_case0_sensor_diff_iter#.vtk` and `adjoint_case0_iter#.vtk`. The first two show the same things as before but for every iteration of the optimization process. The last one shows the adjoint displacements, as well as the gradient with and without smoothing.

![truss_target_and_sensors](https://github.com/user-attachments/assets/ce173023-307e-446a-8bc9-5f177ec2d136)
*Target configuration and sensor locations*

![truss_optim](https://github.com/user-attachments/assets/d4dd0541-6343-4aa4-8de9-440d2e7615b1)
*Strength factor obtained. Identical to target.*

