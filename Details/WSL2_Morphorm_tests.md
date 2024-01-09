Start testing: Jan 09 04:02 MST
----------------------------------------------------------
1/37 Testing: AD_Elastic_Tet4_timing
1/37 Test: AD_Elastic_Tet4_timing
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DANALYZE_EXECUTABLE=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-ioe45bxlacsgpgnvevjukf2stn2xrfqc/bin/analyze" "-DCONFIG_FILE=soap.xml" "-DRUN_TIME=3.0" "-DNUM_RUNS=2" "-P" "/home/hansen/Codes/Morphorm/morphormtests/tools/timer.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/AD_Elastic_Tet4
"AD_Elastic_Tet4_timing" start time: Jan 09 04:02 MST
Output:
----------------------------------------------------------
<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"AD_Elastic_Tet4_timing" end time: Jan 09 04:02 MST
"AD_Elastic_Tet4_timing" time elapsed: 00:00:00
----------------------------------------------------------

2/37 Testing: AD_Elastic_Tet4_regression
2/37 Test: AD_Elastic_Tet4_regression
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DANALYZE_EXECUTABLE=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-ioe45bxlacsgpgnvevjukf2stn2xrfqc/bin/analyze" "-DCONFIG_FILE=soap.xml" "-DOUTPUT_DATA=output_data.exo" "-DGOLD_DATA=/home/hansen/Codes/Morphorm/morphormtests/AD_Elastic_Tet4/gold_data.exo" "-DDIFF_CONF=/home/hansen/Codes/Morphorm/morphormtests/AD_Elastic_Tet4/exo.diff" "-DDIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-P" "/home/hansen/Codes/Morphorm/morphormtests/tools/compare.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/AD_Elastic_Tet4
"AD_Elastic_Tet4_regression" start time: Jan 09 04:02 MST
Output:
----------------------------------------------------------
Teuchos::GlobalMPISession::GlobalMPISession(): started processor with name GlenDows and rank 0!
 Reading input File: soap.xml

Running Analyze Version 0.0.0

Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Warning: 'Exponent' Parameter not found
Warning: Using default value (3.0)
Summary: GraphTools (Metis)
===========================
  Time
             time for reordering:   0.480592 s

TachoSolver: Analyze Linear System
==================================
Summary: SymbolicFactorize
==========================
  Time
             time for symbolic factorization:                   0.021510 s
             time for allocation of supernode data structure:   0.766004 s
             time for additional calculations:                  0.000668 s
             total time spent:                                  0.788182 s

  Linear system A
             number of equations:                                 111042
             number of nonzeros:                                 4764438 ( 0.04 % )

  Factors U
             number of nonzeros:                                74780034 ( 0.30 % )
             number of subgraphs:                                      1
             number of supernodes:                                 15014
             height of supernodal tree:                               38
             number of leaf supernodes:                             4185
             max number of children in tree:                           3
             size of largest supernode:                             1614
             size of largest schur size:                            2975

  Memory
             memory used:                                         8.7938 MB
             peak memory used:                                  296.5985 MB

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools, Cholesky (SerialFactorization)
=====================================================
  Time
             time for copying A into supernodes:                0.072770 s
             time for numeric factorization:                    3.623437 s
             total time spent:                                  3.696207 s

  Memory
             memory used in factorization:                       639.796 MB
             peak memory used in factorization:                  707.343 MB

  FLOPs
             gflop   for numeric factorization:                  112.192 GFLOP
             gflop/s for numeric factorization:                   30.963 GFLOP/s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools, Cholesky (SerialSolve:   1)
==================================================
  Time
             time for extra work e.g.,copy rhs:                 0.010032 s
             time for numeric solve:                            0.094673 s
             total time spent:                                  0.104705 s
  Memory
             memory used in solve:                               639.796 MB

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.245522e-06	Residual norm: 3.174853e-02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.245522e-06	Residual norm: 2.338616e-14



REPORT: State data not provided by physics so not written to output file.
TachoSolver: Release
====================
Summary: NumericTools (Release)
===============================
  Memory
             memory used now:                                      0.000 MB
             peak memory used:                                   707.343 MB


   *****************************************************************
              EXODIFF	(Version: 3.26) Modified: 2023-05-01
              Authors:  Richard Drake, rrdrake@sandia.gov           
                        Greg Sjaardema, gdsjaar@sandia.gov          
              Run on    2024/01/09   04:02:43 MST
   *****************************************************************

Reading first file ... 
Reading second file ... 
  FILE 1: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/AD_Elastic_Tet4/output_data.exo
   Title: Analyze output
          Dim = 3, Nodes = 37014, Elements = 202560, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 3, Element = 0, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  FILE 2: /home/hansen/Codes/Morphorm/morphormtests/AD_Elastic_Tet4/gold_data.exo
   Title: cubit(soap.exo): 11/10/2021: 09:44:52
          Dim = 3, Nodes = 37014, Elements = 202560, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 4, Element = 0, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  COMMAND FILE: /home/hansen/Codes/Morphorm/morphormtests/AD_Elastic_Tet4/exo.diff


Nodal coordinates will be compared:
   ...             tol:    1e-05 (relative), floor:        0
Time step values will be compared:
   ...             tol:    1e-06 (relative), floor:        0
No Global variables on either file.
Nodal variables to be compared:
   displacement X  tol:    0.001 (relative), floor:    1e-09
   displacement Y          0.001 (relative),           1e-09
   displacement Z          0.001 (relative),           1e-09
No Element variables on either file.
No Element Attribute variables on either file.
No Nodeset variables on either file.
No Sideset variables on either file.
Sideset Distribution Factors will be compared:
   ...             tol:    1e-06 (relative), floor:        0
No Edgeblock variables on either file.
No Faceblock variables on either file.

  ==============================================================
   NOTE: All node and element ids are reported as global ids.

Sideset Distribution Factors:
  --------- Time step 1, 0.0000000e+00 ~ 0.0000000e+00, rel diff:  0.00000e+00 ---------
Nodal variables:

exodiff: Files are the same

<end of output>
Test time =   8.57 sec
----------------------------------------------------------
Test Passed.
"AD_Elastic_Tet4_regression" end time: Jan 09 04:02 MST
"AD_Elastic_Tet4_regression" time elapsed: 00:00:08
----------------------------------------------------------

3/37 Testing: Analyze_CompMin3D_Restart_OC
3/37 Test: Analyze_CompMin3D_Restart_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_Restart_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Restart_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_Restart_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_Restart_OC
"Analyze_CompMin3D_Restart_OC" start time: Jan 09 04:02 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_prune_and_refine_processors" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "prune_mesh" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "prune_threshold" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "number_buffer_layers" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "number_prune_and_refine_processors" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "prune_and_refine_path" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "number_prune_and_refine_processors" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_Restart_OC/mpirun.source
Mesh Name: initialguess.exo
Reading in input Mesh...
PerceptMesh:: opening initialguess.exo
PerceptMesh:: opening bolted_bracket.exo
Beginning Transfer
Applying Transfer
Writing output mesh..
Saving mesh bolted_bracket_mod.exo ... done
Done writing output mesh..

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_Restart_OC/Analyze_CompMin3D_Restart_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_Restart_OC/Analyze_CompMin3D_Restart_OC.ref.exo
<end of output>
Test time =   7.80 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_Restart_OC" end time: Jan 09 04:02 MST
"Analyze_CompMin3D_Restart_OC" time elapsed: 00:00:07
----------------------------------------------------------

4/37 Testing: Analyze_MassProp3D_MMA
4/37 Test: Analyze_MassProp3D_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_MassProp3D_MMA/mpirun.source" "-DTEST_NAME=Analyze_MassProp3D_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_MassProp3D_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_MassProp3D_MMA
"Analyze_MassProp3D_MMA" start time: Jan 09 04:02 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_MassProp3D_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Operation: (platomain_1) Design Volume
Operation: (platomain_1) Initialize Field
Operation: (platomain_1) Compute Lower Bounds
Operation: (platomain_1) Compute Upper Bounds
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        4.334762e+02   1.395703e+01   5.000000e-02   4.000000e-01  1.797693e+308

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        2.715894e+02   1.948398e+01  -5.944925e-02   6.000000e-01   1.618868e+02

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        1.349664e+02   8.641021e+00  -5.054698e-02   3.132556e-01   1.366230e+02

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        1.896014e+02   2.690578e+01  -6.540507e-02   3.474736e-01   5.463503e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.486624e+02   9.597862e+00  -7.006589e-02   4.260117e-01   4.093902e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        8.802670e+01   9.784977e+00  -6.976071e-02   3.929420e-01   6.063569e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        6.828444e+01   5.205739e+00  -5.330860e-02   3.662350e-01   1.974226e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        4.077081e+01   2.667861e+00  -4.805996e-02   4.469290e-01   2.751362e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        2.863786e+01   1.859937e+00  -2.926975e-02   3.921919e-01   1.213296e+01

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Value
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        2.276793e+01   1.253265e+00  -1.806900e-02   3.208614e-01   5.869927e+00

Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (plato_analyze_3) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_3) Compute Objective Gradient
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.962920e+01   1.054027e+00  -8.654983e-03   3.128224e-01   3.138731e+00

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_MassProp3D_MMA/Analyze_MassProp3D_MMA.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_MassProp3D_MMA/Analyze_MassProp3D_MMA.ref.exo
<end of output>
Test time = 157.55 sec
----------------------------------------------------------
Test Passed.
"Analyze_MassProp3D_MMA" end time: Jan 09 04:05 MST
"Analyze_MassProp3D_MMA" time elapsed: 00:02:37
----------------------------------------------------------

5/37 Testing: Analyze_CompMin2D_OC
5/37 Test: Analyze_CompMin2D_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin2D_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin2D_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin2D_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin2D_OC
"Analyze_CompMin2D_OC" start time: Jan 09 04:05 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin2D_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin2D_OC/Analyze_CompMin2D_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin2D_OC/Analyze_CompMin2D_OC.ref.exo
<end of output>
Test time =   5.27 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin2D_OC" end time: Jan 09 04:05 MST
"Analyze_CompMin2D_OC" time elapsed: 00:00:05
----------------------------------------------------------

6/37 Testing: Analyze_CompMin3D_2Load_OC
6/37 Test: Analyze_CompMin3D_2Load_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2Load_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2Load_OC
"Analyze_CompMin3D_2Load_OC" start time: Jan 09 04:05 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2Load_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2Load_OC/Analyze_CompMin3D_2Load_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2Load_OC/Analyze_CompMin3D_2Load_OC.ref.exo
<end of output>
Test time =  42.96 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2Load_OC" end time: Jan 09 04:06 MST
"Analyze_CompMin3D_2Load_OC" time elapsed: 00:00:42
----------------------------------------------------------

7/37 Testing: Analyze_CompMin3D_MultiBlock_OC
7/37 Test: Analyze_CompMin3D_MultiBlock_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_MultiBlock_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_MultiBlock_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_MultiBlock_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_MultiBlock_OC
"Analyze_CompMin3D_MultiBlock_OC" start time: Jan 09 04:06 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: aluminum, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: steel, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_MultiBlock_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_MultiBlock_OC/Analyze_CompMin3D_MultiBlock_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_MultiBlock_OC/Analyze_CompMin3D_MultiBlock_OC.ref.exo
<end of output>
Test time =   6.46 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_MultiBlock_OC" end time: Jan 09 04:06 MST
"Analyze_CompMin3D_MultiBlock_OC" time elapsed: 00:00:06
----------------------------------------------------------

8/37 Testing: Analyze_CompMin3D_Orthotropic_OC
8/37 Test: Analyze_CompMin3D_Orthotropic_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_Orthotropic_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Orthotropic_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_Orthotropic_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_Orthotropic_OC
"Analyze_CompMin3D_Orthotropic_OC" start time: Jan 09 04:06 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "2.0" for parameter "filter_radius_scale" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_Orthotropic_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_Orthotropic_OC/Analyze_CompMin3D_Orthotropic_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_Orthotropic_OC/Analyze_CompMin3D_Orthotropic_OC.ref.exo
<end of output>
Test time =  46.15 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_Orthotropic_OC" end time: Jan 09 04:07 MST
"Analyze_CompMin3D_Orthotropic_OC" time elapsed: 00:00:46
----------------------------------------------------------

9/37 Testing: Analyze_CompMin3D_2_constraints_KSAL
9/37 Test: Analyze_CompMin3D_2_constraints_KSAL
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2_constraints_KSAL" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2_constraints_KSAL" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2_constraints_KSAL
"Analyze_CompMin3D_2_constraints_KSAL" start time: Jan 09 04:07 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
SHOULDNT BE HERE RIGHT NOW
INFO: Parameter "ks_trust_region_expansion_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_contraction_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_initial_radius_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_max_radius_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "hessian_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_min_trust_region_radius" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "8" for parameter "limited_memory_storage" because it was not set. Context: Optimization Parameters
INFO: Parameter "ks_outer_gradient_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_stationarity_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_control_stagnation_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_outer_actual_reduction_tolerance" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "ks_disable_post_smoothing" because it was not set. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_low" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_mid" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "ks_trust_region_ratio_high" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "al_penalty_parameter" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "al_penalty_scale_factor" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2_constraints_KSAL/Analyze_CompMin3D_2_constraints_KSAL.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2_constraints_KSAL/Analyze_CompMin3D_2_constraints_KSAL.ref.exo
<end of output>
Test time = 108.78 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2_constraints_KSAL" end time: Jan 09 04:08 MST
"Analyze_CompMin3D_2_constraints_KSAL" time elapsed: 00:01:48
----------------------------------------------------------

10/37 Testing: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test: Analyze_CompMin3D_2Loads_1Performer_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Loads_1Performer_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC
"Analyze_CompMin3D_2Loads_1Performer_OC" start time: Jan 09 04:08 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/Analyze_CompMin3D_2Loads_1Performer_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/Analyze_CompMin3D_2Loads_1Performer_OC.ref.exo
<end of output>
Test time =   6.84 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2Loads_1Performer_OC" end time: Jan 09 04:09 MST
"Analyze_CompMin3D_2Loads_1Performer_OC" time elapsed: 00:00:06
----------------------------------------------------------

11/37 Testing: Analyze_DisplacementCriterion_MMA
11/37 Test: Analyze_DisplacementCriterion_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_DisplacementCriterion_MMA/mpirun.source" "-DTEST_NAME=Analyze_DisplacementCriterion_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_DisplacementCriterion_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_DisplacementCriterion_MMA
"Analyze_DisplacementCriterion_MMA" start time: Jan 09 04:09 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_use_ipopt_sub_problem_solver" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "2.0" for parameter "filter_radius_scale" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "initial_density_value" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_DisplacementCriterion_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        3.000000e+01   3.505672e-01   7.192815e-01   5.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        2.721871e+01   3.505672e-01   1.348903e-01   2.836856e-01   2.781292e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        2.565380e+01   3.505672e-01  -7.654799e-03   2.336726e-01   1.564909e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.411325e+01   3.505672e-01  -2.120866e-02   2.590868e-01   1.540544e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.315293e+01   3.505672e-01  -1.402414e-02   2.130526e-01   9.603262e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        2.247317e+01   3.505672e-01  -1.331321e-02   2.098273e-01   6.797562e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        2.192496e+01   3.505672e-01  -1.241302e-02   2.172385e-01   5.482090e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        2.142551e+01   3.505672e-01  -1.919754e-02   1.907261e-01   4.994486e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        2.070611e+01   3.505672e-01  -2.783306e-02   1.890875e-01   7.194043e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.987175e+01   3.505672e-01  -2.372129e-02   1.899284e-01   8.343573e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.906053e+01   3.505672e-01  -1.782649e-02   1.574539e-01   8.112186e-01

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_DisplacementCriterion_MMA/Analyze_DisplacementCriterion_MMA.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_DisplacementCriterion_MMA/Analyze_DisplacementCriterion_MMA.ref.exo
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:63 (message):
  Test failed


<end of output>
Test time = 321.33 sec
----------------------------------------------------------
Test Failed.
"Analyze_DisplacementCriterion_MMA" end time: Jan 09 04:14 MST
"Analyze_DisplacementCriterion_MMA" time elapsed: 00:05:21
----------------------------------------------------------

12/37 Testing: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test: Analyze_FixedBlocks_NoEnforceBounds_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_NoEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC
"Analyze_FixedBlocks_NoEnforceBounds_OC" start time: Jan 09 04:14 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator FixedBlocks.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "initial_density_value" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Operation: (platomain_1) Design Volume
Operation: (platomain_1) Initialize Field
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Compute Lower Bounds
Operation: (platomain_1) Compute Upper Bounds
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) Copy Value
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/Analyze_FixedBlocks_NoEnforceBounds_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/Analyze_FixedBlocks_NoEnforceBounds_OC.ref.exo
<end of output>
Test time = 143.47 sec
----------------------------------------------------------
Test Passed.
"Analyze_FixedBlocks_NoEnforceBounds_OC" end time: Jan 09 04:16 MST
"Analyze_FixedBlocks_NoEnforceBounds_OC" time elapsed: 00:02:23
----------------------------------------------------------

13/37 Testing: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test: Analyze_FixedBlocks_DefaultEnforceBounds_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" start time: Jan 09 04:16 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator FixedBlocks.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "initial_density_value" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Operation: (platomain_1) Design Volume
Operation: (platomain_1) Initialize Field
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Compute Lower Bounds
Operation: (platomain_1) Compute Upper Bounds
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Value
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Value 1
Operation: (platomain_1) Copy Value
Operation: (platomain_1) EnforceBounds
Operation: (plato_analyze_2) Write Output
Operation: (platomain_1) PlatoMainOutput
Operation: (platomain_1) Filter Control
Operation: (plato_analyze_2) Compute Objective Gradient
Operation: (platomain_1) Aggregate Data
Operation: (platomain_1) Filter Gradient
Operation: (platomain_1) Filter Control
Operation: (platomain_1) Compute Constraint Gradient 1
Operation: (platomain_1) Filter Gradient
EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/Analyze_FixedBlocks_DefaultEnforceBounds_OC.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/Analyze_FixedBlocks_DefaultEnforceBounds_OC.ref.exo
<end of output>
Test time = 147.94 sec
----------------------------------------------------------
Test Passed.
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" end time: Jan 09 04:19 MST
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" time elapsed: 00:02:27
----------------------------------------------------------

14/37 Testing: Analyze_Helmholtz3D_Projection_OC
14/37 Test: Analyze_Helmholtz3D_Projection_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_Projection_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_Projection_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Helmholtz3D_Projection_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_Projection_OC
"Analyze_Helmholtz3D_Projection_OC" start time: Jan 09 04:19 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
SHOULDNT BE HERE RIGHT NOW
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_Projection_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpiexec noticed that process rank 2 with PID 0 on node GlenDows exited on signal 11 (Segmentation fault).
--------------------------------------------------------------------------
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.40 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_Projection_OC" end time: Jan 09 04:19 MST
"Analyze_Helmholtz3D_Projection_OC" time elapsed: 00:00:01
----------------------------------------------------------

15/37 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test: Analyze_Helmholtz3D_SurfaceLengthScale_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" start time: Jan 09 04:19 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpiexec noticed that process rank 2 with PID 0 on node GlenDows exited on signal 11 (Segmentation fault).
--------------------------------------------------------------------------
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.69 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" end time: Jan 09 04:19 MST
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" time elapsed: 00:00:01
----------------------------------------------------------

16/37 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" start time: Jan 09 04:19 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpiexec noticed that process rank 2 with PID 0 on node GlenDows exited on signal 11 (Segmentation fault).
--------------------------------------------------------------------------
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.64 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" end time: Jan 09 04:19 MST
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" time elapsed: 00:00:01
----------------------------------------------------------

17/37 Testing: Analyze_Uncertain_Load_OC
17/37 Test: Analyze_Uncertain_Load_OC
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Uncertain_Load_OC/mpirun.source" "-DTEST_NAME=Analyze_Uncertain_Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Uncertain_Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Uncertain_Load_OC
"Analyze_Uncertain_Load_OC" start time: Jan 09 04:19 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-2" for parameter "oc_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-5" for parameter "oc_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "oc_gradient_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Uncertain_Load_OC/mpirun.source
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpiexec detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[43042,1],1]
  Exit code:    1
--------------------------------------------------------------------------
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   2.38 sec
----------------------------------------------------------
Test Failed.
"Analyze_Uncertain_Load_OC" end time: Jan 09 04:19 MST
"Analyze_Uncertain_Load_OC" time elapsed: 00:00:02
----------------------------------------------------------

18/37 Testing: Analyze_Thermal_Opt_MMA
18/37 Test: Analyze_Thermal_Opt_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Thermal_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Thermal_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Thermal_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Thermal_Opt_MMA
"Analyze_Thermal_Opt_MMA" start time: Jan 09 04:19 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "thermal_expansivity" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
INFO: Parameter "reference_temperature" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_thermal
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Thermal_Opt_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.666205e+03   3.381591e+02  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        6.705365e+02   9.407438e+01   9.321645e-03   8.000000e-01   9.956684e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        4.032227e+02   4.627689e+01  -1.640712e-02   3.056309e-01   2.673138e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.103935e+02   1.923251e+01  -1.427942e-02   2.653003e-01   1.928292e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.287898e+02   1.021007e+01  -1.288800e-02   2.881776e-01   8.160369e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        9.297109e+01   7.118785e+00  -1.009045e-02   2.525482e-01   3.581873e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        8.037308e+01   6.012140e+00  -4.829263e-03   2.491443e-01   1.259801e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        7.534636e+01   5.454078e+00  -2.717898e-03   2.151037e-01   5.026721e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        7.261433e+01   5.103938e+00  -1.639056e-03   2.198858e-01   2.732029e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        7.101364e+01   4.884630e+00  -9.717682e-04   2.252594e-01   1.600689e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        7.010486e+01   4.751361e+00  -5.824144e-04   2.096773e-01   9.087819e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        6.957849e+01   4.667292e+00  -3.630854e-04   2.249686e-01   5.263668e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        6.925083e+01   4.611994e+00  -2.485358e-04   2.266419e-01   3.276635e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        6.903174e+01   4.571430e+00  -1.738005e-04   2.280248e-01   2.190910e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        6.889280e+01   4.543690e+00  -1.059577e-04   2.196967e-01   1.389398e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        6.880578e+01   4.523091e+00  -7.899624e-05   2.210240e-01   8.701222e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        6.874169e+01   4.507561e+00  -6.094266e-05   2.138227e-01   6.409547e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        6.868646e+01   4.494728e+00  -5.084920e-05   2.555941e-01   5.523155e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        6.863878e+01   4.483468e+00  -3.989838e-05   2.458259e-01   4.767807e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        6.859728e+01   4.474421e+00  -3.706775e-05   3.752416e-01   4.150276e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        6.855535e+01   4.466738e+00  -3.315029e-05   3.910544e-01   4.192876e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        6.851766e+01   4.460491e+00  -2.727558e-05   4.037443e-01   3.768231e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        6.848371e+01   4.455092e+00  -2.368299e-05   4.979334e-01   3.395944e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        6.845011e+01   4.450128e+00  -2.229951e-05   4.191651e-01   3.360023e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        6.841643e+01   4.445536e+00  -1.951712e-05   3.882191e-01   3.367315e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        6.838493e+01   4.441952e+00  -1.748057e-05   4.065159e-01   3.149704e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
26        27        6.835559e+01   4.439038e+00  -1.582556e-05   4.989072e-01   2.934295e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
27        28        6.832970e+01   4.435964e+00  -1.395400e-05   4.762293e-01   2.588994e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
28        29        6.830447e+01   4.433233e+00  -1.246214e-05   4.731831e-01   2.523535e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
29        30        6.828049e+01   4.430788e+00  -1.165683e-05   3.764589e-01   2.397928e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
30        31        6.825149e+01   4.428255e+00  -1.421127e-05   4.960027e-01   2.899654e-02

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Thermal_Opt_MMA/Analyze_Thermal_Opt_MMA.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Thermal_Opt_MMA/Analyze_Thermal_Opt_MMA.ref.exo
<end of output>
Test time =  35.71 sec
----------------------------------------------------------
Test Passed.
"Analyze_Thermal_Opt_MMA" end time: Jan 09 04:20 MST
"Analyze_Thermal_Opt_MMA" time elapsed: 00:00:35
----------------------------------------------------------

19/37 Testing: Analyze_Tmech_Opt_MMA
19/37 Test: Analyze_Tmech_Opt_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Tmech_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Tmech_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Tmech_Opt_MMA
"Analyze_Tmech_Opt_MMA" start time: Jan 09 04:20 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Tmech_Opt_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.696805e+01   2.819175e+00  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        6.732735e+00   7.584611e-01   6.614878e-03   8.000000e-01   1.023532e+01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        4.196841e+00   4.109763e-01  -1.476798e-02   2.402322e-01   2.535893e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.512193e+00   2.074632e-01  -1.127465e-02   2.059715e-01   1.684649e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.761028e+00   1.285101e-01  -7.621750e-03   2.234609e-01   7.511650e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        1.359962e+00   9.097150e-02  -5.894429e-03   2.061459e-01   4.010655e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.149921e+00   7.277677e-02  -3.886250e-03   2.367486e-01   2.100414e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.042218e+00   6.388444e-02  -2.475278e-03   1.931121e-01   1.077024e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        9.829769e-01   5.923745e-02  -1.555128e-03   1.833557e-01   5.924148e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        9.503346e-01   5.667198e-02  -9.512334e-04   2.003263e-01   3.264232e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        9.326706e-01   5.513845e-02  -6.293504e-04   2.031976e-01   1.766393e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        9.224865e-01   5.420203e-02  -3.889684e-04   1.887767e-01   1.018415e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        9.165883e-01   5.361362e-02  -2.643359e-04   1.913503e-01   5.898181e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        9.131999e-01   5.326320e-02  -1.629701e-04   1.790308e-01   3.388404e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        9.112002e-01   5.304533e-02  -1.087792e-04   1.603424e-01   1.999722e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        9.098549e-01   5.289311e-02  -7.222195e-05   1.481808e-01   1.345270e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        9.089740e-01   5.278945e-02  -5.109592e-05   1.522902e-01   8.808746e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        9.083346e-01   5.271270e-02  -3.868961e-05   1.761507e-01   6.394675e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        9.079315e-01   5.265822e-02  -2.984619e-05   1.585957e-01   4.030463e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        9.077110e-01   5.262387e-02  -2.013232e-05   1.870622e-01   2.204862e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        9.075879e-01   5.260031e-02  -1.558417e-05   1.435603e-01   1.231638e-04

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Tmech_Opt_MMA/Analyze_Tmech_Opt_MMA.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Tmech_Opt_MMA/Analyze_Tmech_Opt_MMA.ref.exo
exodiff: ERROR: .. First file has 0 result times while the second file has 21.
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:63 (message):
  Test failed


<end of output>
Test time = 433.49 sec
----------------------------------------------------------
Test Failed.
"Analyze_Tmech_Opt_MMA" end time: Jan 09 04:27 MST
"Analyze_Tmech_Opt_MMA" time elapsed: 00:07:13
----------------------------------------------------------

20/37 Testing: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test: Analyze_Tmech_PNorm_Opt_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_PNorm_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Tmech_PNorm_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Tmech_PNorm_Opt_MMA
"Analyze_Tmech_PNorm_Opt_MMA" start time: Jan 09 04:27 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        3.854792e+06   1.331142e+06  -6.050715e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        3.604654e+06   4.514083e+05  -8.547328e-02   8.000000e-01   2.501379e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        3.351884e+06   6.080187e+05  -7.938158e-02   4.257884e-01   2.527707e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.745416e+06   1.165039e+05  -5.237625e-02   4.999964e-01   6.064677e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.480510e+06   3.176631e+05  -6.377411e-02   4.999810e-01   2.649058e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        2.113906e+06   1.831206e+05  -4.391287e-02   4.994906e-01   3.666037e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.781896e+06   1.295461e+05  -3.152385e-02   4.999871e-01   3.320108e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.615596e+06   1.040709e+05  -2.314669e-02   4.999778e-01   1.662992e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.525586e+06   1.045899e+05  -2.310416e-02   4.999859e-01   9.001036e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.413666e+06   9.460990e+04  -2.248394e-02   4.999921e-01   1.119199e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.273074e+06   7.958819e+04  -2.107024e-02   4.999870e-01   1.405923e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        1.148725e+06   7.420867e+04  -1.636761e-02   4.999838e-01   1.243490e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        1.016684e+06   5.818701e+04  -1.403632e-02   4.999803e-01   1.320412e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        9.129293e+05   4.525914e+04  -7.065268e-03   4.998208e-01   1.037543e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        8.352002e+05   4.187702e+04  -4.928934e-03   3.199146e-01   7.772905e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        7.702146e+05   3.790022e+04  -3.673275e-03   3.464398e-01   6.498566e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        7.162438e+05   3.570091e+04  -2.997389e-03   2.357279e-01   5.397079e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        6.731025e+05   3.445660e+04  -2.582731e-03   2.739563e-01   4.314123e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        6.377044e+05   3.320348e+04  -2.366808e-03   3.687936e-01   3.539814e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        6.069367e+05   3.172858e+04  -2.232783e-03   3.223945e-01   3.076768e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        5.782367e+05   3.010934e+04  -2.240565e-03   3.784767e-01   2.869999e+04

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Tmech_PNorm_Opt_MMA/Analyze_Tmech_PNorm_Opt_MMA.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Tmech_PNorm_Opt_MMA/Analyze_Tmech_PNorm_Opt_MMA.ref.exo
exodiff: ERROR: .. First file has 0 result times while the second file has 21.
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:63 (message):
  Test failed


<end of output>
Test time = 431.14 sec
----------------------------------------------------------
Test Failed.
"Analyze_Tmech_PNorm_Opt_MMA" end time: Jan 09 04:34 MST
"Analyze_Tmech_PNorm_Opt_MMA" time elapsed: 00:07:11
----------------------------------------------------------

21/37 Testing: Analyze_VolAvgTensile_MMA
21/37 Test: Analyze_VolAvgTensile_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_VolAvgTensile_MMA/mpirun.source" "-DTEST_NAME=Analyze_VolAvgTensile_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_VolAvgTensile_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_VolAvgTensile_MMA
"Analyze_VolAvgTensile_MMA" start time: Jan 09 04:34 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
SHOULDNT BE HERE RIGHT NOW
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_VolAvgTensile_MMA/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        1.080048e+01   3.928770e+00  -1.355550e-02   3.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        5.977540e+00   1.729093e+00  -1.257327e-02   9.999953e-02   4.822942e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        3.726146e+00   9.251407e-01  -1.076632e-02   9.999897e-02   2.251394e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.470900e+00   5.409752e-01  -9.057983e-03   9.999866e-02   1.255246e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.955572e+00   3.971386e-01  -4.394499e-03   9.999824e-02   5.153275e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        1.657899e+00   3.186644e-01  -3.744971e-03   9.999782e-02   2.976727e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.414500e+00   2.548874e-01  -3.715772e-03   9.999788e-02   2.433998e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.205330e+00   2.020493e-01  -3.644235e-03   9.999808e-02   2.091699e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.076041e+00   1.660043e-01  -2.651132e-03   9.999753e-02   1.292888e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.005137e+00   1.474434e-01  -1.670633e-03   9.999765e-02   7.090397e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        9.663265e-01   1.378220e-01  -1.023654e-03   9.999723e-02   3.881045e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        9.429020e-01   1.322833e-01  -7.130595e-04   9.999734e-02   2.342456e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        9.260409e-01   1.283557e-01  -5.665911e-04   9.999675e-02   1.686111e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        9.132193e-01   1.252985e-01  -4.517077e-04   9.999420e-02   1.282155e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        9.032362e-01   1.228176e-01  -3.752919e-04   9.998646e-02   9.983155e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        8.949554e-01   1.207439e-01  -3.394485e-04   9.999023e-02   8.280745e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        8.880103e-01   1.190750e-01  -2.930271e-04   9.997337e-02   6.945127e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        8.826097e-01   1.178065e-01  -2.285629e-04   9.998550e-02   5.400541e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        8.782565e-01   1.167760e-01  -1.801166e-04   9.997178e-02   4.353205e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        8.744466e-01   1.158355e-01  -1.574732e-04   9.997557e-02   3.809979e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        8.532164e-01   1.036433e-01  -4.875750e-04   9.998418e-02   2.123012e-02

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_VolAvgTensile_MMA/Analyze_VolAvgTensile_MMA.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_VolAvgTensile_MMA/Analyze_VolAvgTensile_MMA.ref.exo
<end of output>
Test time =   6.41 sec
----------------------------------------------------------
Test Passed.
"Analyze_VolAvgTensile_MMA" end time: Jan 09 04:34 MST
"Analyze_VolAvgTensile_MMA" time elapsed: 00:00:06
----------------------------------------------------------

22/37 Testing: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test: Analyze_Thermomechanics_MMA_IPOPT
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source" "-DTEST_NAME=Analyze_Thermomechanics_MMA_IPOPT" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/epu" "-DSEACAS_EXODIFF=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff" "-DSEACAS_DECOMP=/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/decomp" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Thermomechanics_MMA_IPOPT" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Thermomechanics_MMA_IPOPT
"Analyze_Thermomechanics_MMA_IPOPT" start time: Jan 09 04:34 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "normalize_in_aggregator" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Auto-determining whether to normalize in aggregator because normalize_in_aggregator parameter was not set.
INFO: Auto-determined not to normalize in aggregator.
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-6" for parameter "mma_control_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_objective_stagnation_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Parameter "projection_type" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Parameter "filter_radius_absolute" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "1" for parameter "filter_power" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "write_restart_file" because it was not set. Context: Optimization Parameters
INFO: Parameter "initial_guess_field_name" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "epu" for parameter "output_method" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source

####################################################################################
#                                                                                  #
#                                                                                  #
#  888b     d888                           888                                     #
#  8888b   d8888                           888                                     #
#  88888b.d88888                           888                                     #
#  888Y88888P888  .d88b.  888d888 88888b.  88888b.   .d88b.  888d888 88888b.d88b.  #
#  888 Y888P 888 d88''88b 888P'   888 '88b 888 '88b d88''88b 888P'   888 '888 '88b #
#  888  Y8P  888 888  888 888     888  888 888  888 888  888 888     888  888  888 #
#  888   '   888 Y88..88P 888     888 d88P 888  888 Y88..88P 888     888  888  888 #
#  888       888  'Y88P'  888     88888P'  888  888  'Y88P'  888     888  888  888 #
#                                 888                                              #
#                                 888  DIGITAL ENGINEERING INNOVATORS              #
#                                 888                                              #
#                                      Questions? contact info@morphorm.com        #
#                                                                                  #
####################################################################################

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
0         1        2.705320e+01   3.021707e+00   0.000000e+00   5.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        1.719441e+01   1.390017e+00  -5.030576e-02   3.011430e-01   9.858785e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        1.110857e+01   7.698865e-01  -2.251107e-02   2.344889e-01   6.085842e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        8.827219e+00   5.869307e-01  -9.864236e-03   2.873759e-01   2.281353e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        8.016076e+00   5.175289e-01  -4.255851e-03   2.040012e-01   8.111431e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        7.649492e+00   4.855247e-01  -2.803529e-03   2.254064e-01   3.665834e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        7.434978e+00   4.664214e-01  -1.553243e-03   1.845269e-01   2.145145e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        7.295427e+00   4.545342e-01  -1.102700e-03   1.779262e-01   1.395512e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        7.191073e+00   4.459108e-01  -8.484776e-04   1.574387e-01   1.043533e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        7.084742e+00   4.371817e-01  -9.039840e-04   1.323150e-01   1.063310e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        6.918876e+00   4.235021e-01  -1.543124e-03   1.949826e-01   1.658665e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        6.616935e+00   4.010538e-01  -3.621327e-03   2.356861e-01   3.019406e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        6.270642e+00   3.781154e-01  -3.952378e-03   2.416156e-01   3.462938e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        5.989133e+00   3.598374e-01  -3.692349e-03   2.608370e-01   2.815088e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        5.784181e+00   3.460619e-01  -2.613176e-03   3.050484e-01   2.049518e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        5.651288e+00   3.366671e-01  -1.866949e-03   3.668478e-01   1.328926e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        5.565481e+00   3.297176e-01  -1.270944e-03   3.187218e-01   8.580698e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        5.512751e+00   3.247619e-01  -8.605527e-04   3.287700e-01   5.272998e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        5.479393e+00   3.208097e-01  -5.061973e-04   3.134166e-01   3.335798e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        5.457416e+00   3.179022e-01  -3.647669e-04   3.668969e-01   2.197749e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        5.440773e+00   3.154280e-01  -2.788849e-04   3.152616e-01   1.664274e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        5.427365e+00   3.134094e-01  -2.250813e-04   3.127864e-01   1.340856e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        5.416751e+00   3.117270e-01  -1.797367e-04   4.700444e-01   1.061332e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        5.407821e+00   3.102994e-01  -1.513776e-04   3.486725e-01   8.930668e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        5.400261e+00   3.090983e-01  -1.279075e-04   4.071210e-01   7.559100e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        5.393638e+00   3.080223e-01  -1.078934e-04   3.922690e-01   6.623145e-03

EPU was skipped becasue there is only one file part.
Running the command:
/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-efm3xnh4nhbduhm4jxcsnj4xeau4ukif/bin/exodiff;-i;-m;-f;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Thermomechanics_MMA_IPOPT/Analyze_Thermomechanics_MMA_IPOPT.exodiff_commands;platomain.exo;/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_Thermomechanics_MMA_IPOPT/Analyze_Thermomechanics_MMA_IPOPT.ref.exo
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgentest.cmake:63 (message):
  Test failed


<end of output>
Test time =  70.76 sec
----------------------------------------------------------
Test Failed.
"Analyze_Thermomechanics_MMA_IPOPT" end time: Jan 09 04:35 MST
"Analyze_Thermomechanics_MMA_IPOPT" time elapsed: 00:01:10
----------------------------------------------------------

23/37 Testing: Analyze_ParallelESP_MMA
23/37 Test: Analyze_ParallelESP_MMA
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt/bin/cmake" "-DTEST_COMMAND=source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_ParallelESP_MMA/mpirun.source" "-DXMLGEN_COMMAND=/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DDATA_DIR=/home/hansen/Codes/Morphorm/morphormtests/enginetests/Analyze_ParallelESP_MMA" "-DOUT_FILE=rocker_opt.csm" "-DGOLD_FILE=solution.csm.gold" "-DNUMDIFF_COMMAND=NUMDIFF_COMMAND-NOTFOUND" "-DNUMDIFF_ABSOLUTE=FALSE" "-DNUMDIFF_TOLERANCE=1e-8" "-P" "/home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgennumdifftest.cmake"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_ParallelESP_MMA
"Analyze_ParallelESP_MMA" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------
Running the command:
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Setting the mma_control_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Setting the mma_objective_stagnation_tolerance parameter to -1. Explicitly set this value to something else if desired.
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "kernel" for parameter "filter_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.5" for parameter "mma_move_limit" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.2" for parameter "mma_asymptote_expansion" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.7" for parameter "mma_asymptote_contraction" because it was not set. Context: Optimization Parameters
INFO: Using default value of "50" for parameter "mma_max_sub_problem_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "mma_output_subproblem_diagnostics" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0.0015" for parameter "mma_sub_problem_initial_penalty" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1.025" for parameter "mma_sub_problem_penalty_multiplier" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-8" for parameter "mma_sub_problem_feasibility_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "5" for parameter "problem_update_frequency" because it was not set. Context: Optimization Parameters
INFO: Parameter "number_refines" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Using default value of "pbicgstab" for parameter "amgx_solver_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1000" for parameter "amgx_max_iterations" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "amgx_print_solver_stats" because it was not set. Context: Optimization Parameters
INFO: Using default value of "1e-12" for parameter "amgx_solver_tolerance" because it was not set. Context: Optimization Parameters
INFO: Using default value of "density" for parameter "discretization" because it was not set. Context: Optimization Parameters
INFO: Parameter "mass_density" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Material ID: 1, Material Model: isotropic_linear_elastic
Running the command:
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_ParallelESP_MMA/mpirun.source
source /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/enginetests/Analyze_ParallelESP_MMA/mpirun.source
Traceback (most recent call last):
  File "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-ubzoocjjlagabwdhozx6orq6e6vunlb4/etc/esp/mesh.py", line 1, in <module>
    import ESPtools
  File "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-ubzoocjjlagabwdhozx6orq6e6vunlb4/etc/esp/ESPtools.py", line 5, in <module>
    from pyCAPS import capsProblem
ModuleNotFoundError: No module named 'pyCAPS'
 Plato CLI: Generating exodus mesh from csm model
*******************************
ESP operation failed.. aborting
*******************************
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpiexec detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[42933,1],1]
  Exit code:    1
--------------------------------------------------------------------------
CMake Error at /home/hansen/Codes/Morphorm/morphormtests/base/config/runxmlgennumdifftest.cmake:16 (message):
  run failed


<end of output>
Test time =   2.83 sec
----------------------------------------------------------
Test Failed.
"Analyze_ParallelESP_MMA" end time: Jan 09 04:35 MST
"Analyze_ParallelESP_MMA" time elapsed: 00:00:02
----------------------------------------------------------

24/37 Testing: runPlatoMathHelpersUnitTests
24/37 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runPlatoMathHelpersUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.3e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest ... [Passed] (0.00496 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect_UnitTest ... [Passed] (5.97e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect2_UnitTest ... [Passed] (5.41e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_is_same_UnitTest ... [Passed] (1.98e-05 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect_UnitTest ... [Passed] (0.000119 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_1_UnitTest ... [Passed] (6.61e-05 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_SortColumnEntries_UnitTest ... [Passed] (0.00335 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_ToFromFull_UnitTest ... [Passed] (0.00426 sec)
8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... 
 pth::is_same(tMatrixAB->rowMap(), tSlowDumbMatrixAB->rowMap()) = 1 == true : passed
 pth::is_equivalent(tMatrixAB->rowMap(), tMatrixAB->columnIndices(), tMatrixAB->entries(), tSlowDumbMatrixAB->columnIndices(), tSlowDumbMatrixAB->entries()) = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:428
 [FAILED]  (0.00825 sec) PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest
 Location: /home/hansen/Codes/Morphorm/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:412
 
9. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusEqualsMatrix_UnitTest ... [Passed] (0.00323 sec)
10. PlatoAnalyzeUnitTests_PlatoMathHelpers_GetDataAsNonBlock_UnitTest ... [Passed] (1.77e-05 sec)
11. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSum_UnitTest ... [Passed] (6.4e-06 sec)
12. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_1_UnitTest ... [Passed] (6.4e-06 sec)
13. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_2_UnitTest ... [Passed] (8.9e-06 sec)
14. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbRowSummedInverseMultiply_UnitTest ... [Passed] (2.3e-05 sec)
15. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSummedInverseMultiply_UnitTest ... [Passed] (1.35e-05 sec)
16. PlatoAnalyzeUnitTests_PlatoMathHelpers_CondenseMatrix_1_UnitTest ... [Passed] (0.000217 sec)
17. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_1_UnitTest ... [Passed] (2.45e-05 sec)
18. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_2_UnitTest ... [Passed] (4.88e-05 sec)
19. PlatoAnalyzeUnitTests_PlatoMathHelpers_VectorTimesMatrixPlusVector_UnitTest ... [Passed] (1.7e-05 sec)
20. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusMatrix_1_UnitTest ... [Passed] (0.000102 sec)
21. PlatoAnalyzeUnitTests_PlatoMathHelpers_InvertLocalMatrices_UnitTest ... [Passed] (9.15e-05 sec)
22. PlatoAnalyzeUnitTests_PlatoMathHelpers_ConditionalExpression_UnitTest ... [Passed] (1.02e-05 sec)
23. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixTimesVectorPlusVector_UnitTest ... [Passed] (0.00356 sec)
24. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_3_UnitTest ... [Passed] (0.000172 sec)
25. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect2_UnitTest ... [Passed] (0.000151 sec)
26. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest ... 
 pth::is_same(tMatrixB1A1->rowMap(), tSlowDumbMatrixB1A1->rowMap()) = 1 == true : passed
 pth::is_equivalent(tMatrixB1A1->rowMap(), tMatrixB1A1->columnIndices(), tMatrixB1A1->entries(), tSlowDumbMatrixB1A1->columnIndices(), tSlowDumbMatrixB1A1->entries()) = 1 == true : passed
 pth::is_same(tMatrixA1B3->rowMap(), tSlowDumbMatrixA1B3->rowMap()) = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1614
 pth::is_equivalent(tMatrixA1B3->rowMap(), tMatrixA1B3->columnIndices(), tMatrixA1B3->entries(), tSlowDumbMatrixA1B3->columnIndices(), tSlowDumbMatrixA1B3->entries()) = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1615
 pth::is_same(tMatrixA2B3->rowMap(), tSlowDumbMatrixA2B3->rowMap()) = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1619
 pth::is_equivalent(tMatrixA2B3->rowMap(), tMatrixA2B3->columnIndices(), tMatrixA2B3->entries(), tSlowDumbMatrixA2B3->columnIndices(), tSlowDumbMatrixA2B3->entries()) = 1 == true : passed
 [FAILED]  (9.28e-05 sec) PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest
 Location: /home/hansen/Codes/Morphorm/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1415
 
27. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeBlockMatrix_UnitTest ... [Passed] (4.2e-05 sec)
28. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeNonBlockMatrix_UnitTest ... [Passed] (2.28e-05 sec)
29. PlatoAnalyzeUnitTests_PlatoMathHelpers_diagonalAveAbs_UnitTest ... [Passed] (5.01e-05 sec)
30. PlatoAnalyzeUnitTests_PlatoMathHelpers_shiftDiagonal_UnitTest ... [Passed] (0.0181 sec)
31. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeSymmetricMatrix_UnitTest ... [Passed] (0.00338 sec)

The following tests FAILED:
    8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... 
    26. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest ... 

Total Time: 0.0516 sec

Summary: total = 32, run = 32, passed = 30, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[42844,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =   2.23 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Jan 09 04:35 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/37 Testing: runBLASUnitTests
25/37 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runBLASUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (8.1e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (0.000815 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000116 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.9e-06 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest ... [Passed] (0.00247 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_copy_UnitTest ... [Passed] (0.0024 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_scale_UnitTest ... [Passed] (0.00131 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_update_UnitTest ... [Passed] (0.00164 sec)

Total Time: 0.00914 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runBLASUnitTests" end time: Jan 09 04:35 MST
"runBLASUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/37 Testing: runElectroThermalUnitTests
26/37 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runElectroThermalUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest ... [Passed] (0.00272 sec)
1. PlatoAnalyzeUnitTests_VolumetricForceJouleHeating_UnitTest ... [Passed] (0.00208 sec)
2. PlatoAnalyzeUnitTests_ProblemEvaluatorElectricalThermal_UnitTest ... TachoSolver: Release
====================
TachoSolver: Release
====================
[Passed] (0.00704 sec)

Total Time: 0.012 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runElectroThermalUnitTests" end time: Jan 09 04:35 MST
"runElectroThermalUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

27/37 Testing: runEllipticNitscheUnitTests
27/37 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runEllipticNitscheUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000216 sec)
1. EllipticNitscheTests_StrainTensor_UnitTest ... [Passed] (0.00247 sec)
2. EllipticNitscheTests_StressTensor_UnitTest ... [Passed] (0.00225 sec)
3. EllipticNitscheTests_ComputeSideCellVolumes_UnitTest ... [Passed] (0.0017 sec)
4. EllipticNitscheTests_ComputeSideCellFaceAreas_UnitTest ... [Passed] (0.00163 sec)
5. EllipticNitscheTests_ComputeCharacteristicLength_UnitTest ... [Passed] (0.00161 sec)
6. EllipticNitscheTests_NitscheTrialElasticStressEvaluator_UnitTest ... [Passed] (0.00171 sec)
7. EllipticNitscheTests_NitscheTestElasticStressEvaluator_UnitTest ... [Passed] (0.00199 sec)
8. EllipticNitscheTests_NitscheDispMisfitEvaluator_UnitTest ... [Passed] (0.00132 sec)
9. EllipticNitscheTests_LinearMechanicalNitscheBC_UnitTest ... [Passed] (0.00169 sec)
10. EllipticNitscheTests_NitscheTrialHeatFluxEvaluator_UnitTest ... [Passed] (0.00169 sec)
11. EllipticNitscheTests_NitscheTestHeatFluxEvaluator_UnitTest ... [Passed] (0.00169 sec)
12. EllipticNitscheTests_NitscheDispMisfitEvaluator2_UnitTest ... [Passed] (0.00169 sec)
13. EllipticNitscheTests_NitscheTempMisfitEvaluator_UnitTest ... [Passed] (0.00174 sec)
14. EllipticNitscheTests_LinearThermalNitscheBC_UnitTest ... [Passed] (0.00133 sec)
15. EllipticNitscheTests_NitscheTrialHyperElasticStressEvaluator_UnitTest ... [Passed] (0.0017 sec)
16. EllipticNitscheTests_NitscheTestHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00176 sec)
17. EllipticNitscheTests_NitscheTrialThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00139 sec)
18. EllipticNitscheTests_NitscheTestThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00177 sec)
19. EllipticNitscheTests_NitscheNonLinearMechanics_UnitTest ... [Passed] (0.00185 sec)
20. EllipticNitscheTests_NitscheNonlinearThermoMechanics_UnitTest ... [Passed] (0.00147 sec)
21. EllipticNitscheTests_FactoryNitscheEvaluator_NonlinearThermoMechanics_UnitTest ... [Passed] (0.00182 sec)

Total Time: 0.0372 sec

Summary: total = 22, run = 22, passed = 22, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runEllipticNitscheUnitTests" end time: Jan 09 04:35 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

28/37 Testing: runLinearMaterialModelUnitTests
28/37 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runLinearMaterialModelUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000138 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.00015 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.63e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.19e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.2e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (5.9e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.56e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.05e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.25e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.19e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.76e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000134 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (0.000103 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.77e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (0.000109 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.67e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.76e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (8.1e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (4.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (0.000108 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.4e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.47e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.3e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.43e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (8.71e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (5.95e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.32e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (9.74e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.28e-05 sec)

Total Time: 0.00307 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Jan 09 04:35 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

29/37 Testing: runPlatoMaterialModelUnitTests
29/37 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runPlatoMaterialModelUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000166 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.63e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000165 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000918 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000103 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000952 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000147 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000227 sec)

Total Time: 0.00303 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Jan 09 04:35 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/37 Testing: runMaterialBasisUnitTests
30/37 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runMaterialBasisUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000268 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000137 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000113 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (8.44e-05 sec)

Total Time: 0.000745 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.12 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Jan 09 04:35 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

31/37 Testing: runReadDataUnitTests
31/37 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runReadDataUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (4.8e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.2e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.2e-05 sec)
3. PlatoAnalyzeUnitTests_readCSV_UnitTest ... [Passed] (0.00454 sec)
4. PlatoAnalyzeUnitTests_uniformSpatialBasis_UnitTest ... [Passed] (0.0113 sec)

Total Time: 0.0162 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runReadDataUnitTests" end time: Jan 09 04:35 MST
"runReadDataUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

32/37 Testing: runPlatoSpatialModelUnitTests
32/37 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runPlatoSpatialModelUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMask_UnitTest ... [Passed] (0.00478 sec)
1. PlatoAnalyzeUnitTests_PlatoModel_UnitTest ... [Passed] (0.00313 sec)
2. PlatoAnalyzeUnitTests_DefaultBlockNotMarkedAsFixed_UnitTest ... [Passed] (0.00283 sec)
3. PlatoAnalyzeUnitTests_FixedBlockIsMarked_UnitTest ... [Passed] (0.00317 sec)
4. PlatoAnalyzeUnitTests_DefaultBlockWorksetControlUnchanged_UnitTest ... [Passed] (0.0035 sec)
5. PlatoAnalyzeUnitTests_FixedBlockWorksetControlGivesOnes_UnitTest ... [Passed] (0.00347 sec)

Total Time: 0.0212 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runPlatoSpatialModelUnitTests" end time: Jan 09 04:35 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

33/37 Testing: runElementUnitTests
33/37 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runElementUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.11e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (6.7e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.7e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.91e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.15e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.3e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.4e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.2e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.4e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.9e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.4e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.5e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.63e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.2e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000157 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000189 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.6e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.9e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.71e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.6e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.9e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000132 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (4.9e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.29e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.4e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.1e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.2e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.4e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.8e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.07e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.1e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.8e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (6.2e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.89e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.09e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.4e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.13e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (5.1e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.1e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (4.27e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (5.87e-05 sec)
42. Tet10_IntegrateExpression_UnitTest ... [Passed] (0.00421 sec)
43. Tet10_JacobianParentCoords_UnitTest ... [Passed] (5.64e-05 sec)
44. Tet10_SurfaceArea_UnitTest ... [Passed] (1.49e-05 sec)
45. Tet4_Tet4_Constants_UnitTest ... [Passed] (3.1e-06 sec)
46. Tet4_Tet4_FaceCubPoints_UnitTest ... [Passed] (6.7e-06 sec)
47. Tet4_Tet4_FaceCubWeights_UnitTest ... [Passed] (2.9e-06 sec)
48. Tet4_MechanicsTet4_CubWeightsSum_UnitTest ... [Passed] (3e-06 sec)
49. Tri3_Tri3_Constants_UnitTest ... [Passed] (2.7e-06 sec)
50. Tri3_Tri3_FaceCubPoints_UnitTest ... [Passed] (2.01e-05 sec)
51. Tri3_Tri3_FaceCubWeights_UnitTest ... [Passed] (3.6e-06 sec)
52. Tri3_MechanicsTri3_Constants_UnitTest ... [Passed] (1.59e-05 sec)
53. Tri3_BasisFunctions_UnitTest ... [Passed] (3.6e-06 sec)
54. Tri3_BasisFunctionGradients_UnitTest ... [Passed] (1.32e-05 sec)
55. Tri6_Tri6_Constants_UnitTest ... [Passed] (2.9e-06 sec)
56. Tri6_Tri6_FaceCubPoints_UnitTest ... [Passed] (2.85e-05 sec)
57. Tri6_Tri6_FaceCubWeights_UnitTest ... [Passed] (4.4e-06 sec)
58. Tri6_MechanicsTri6_Constants_UnitTest ... [Passed] (2.6e-06 sec)
59. Tri6_BasisFunctions_UnitTest ... [Passed] (9.72e-05 sec)
60. Tri6_BasisFunctionGradients_UnitTest ... [Passed] (2.86e-05 sec)
61. Tri6_JacobianParentCoords_UnitTest ... [Passed] (1.01e-05 sec)

Total Time: 0.00707 sec

Summary: total = 62, run = 62, passed = 62, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runElementUnitTests" end time: Jan 09 04:35 MST
"runElementUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

34/37 Testing: runPlatoMathTypesUnitTests
34/37 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runPlatoMathTypesUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000215 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.33e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.57e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5.4e-06 sec)

Total Time: 0.000501 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Jan 09 04:35 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

35/37 Testing: runTensorNormUnitTests
35/37 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runTensorNormUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000185 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (5.39e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (4.84e-05 sec)

Total Time: 0.000414 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.12 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Jan 09 04:35 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

36/37 Testing: runCrsMatrixUtilsUnitTests
36/37 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-uddexmwwodyv72pjykveosjtv3dg3mxt/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests
"runCrsMatrixUtilsUnitTests" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (1.27e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.9e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.8e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.4e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.06e-05 sec)

Total Time: 0.00027 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Jan 09 04:35 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

37/37 Testing: BamG_UnitTester
37/37 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-zu4mo3k/analyzetests/BamG/unittest
"BamG_UnitTester" start time: Jan 09 04:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (8e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (3e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (2e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (2e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (1e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (3e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (1e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (1e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (5e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (5.2e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (1.5e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (3e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (1.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (8e-06 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (2.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (9e-06 sec)

Total Time: 0.000317 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Jan 09 04:35 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Jan 09 04:35 MST

large = 798.62 sec*proc

medium = 530.46 sec*proc

small =  19.71 sec*proc

