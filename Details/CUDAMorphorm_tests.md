Start testing: Mar 05 05:40 MST
----------------------------------------------------------
1/37 Testing: AD_Elastic_Tet4_timing
1/37 Test: AD_Elastic_Tet4_timing
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DANALYZE_EXECUTABLE=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-bazgcllrutlc3n5wddrtyh6hm3ok4emv/bin/analyze" "-DCONFIG_FILE=soap.xml" "-DRUN_TIME=3.0" "-DNUM_RUNS=2" "-P" "/projects/NT_Morph/morphormtests/tools/timer.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/AD_Elastic_Tet4
"AD_Elastic_Tet4_timing" start time: Mar 05 05:40 MST
Output:
----------------------------------------------------------
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"AD_Elastic_Tet4_timing" end time: Mar 05 05:40 MST
"AD_Elastic_Tet4_timing" time elapsed: 00:00:00
----------------------------------------------------------

2/37 Testing: AD_Elastic_Tet4_regression
2/37 Test: AD_Elastic_Tet4_regression
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DANALYZE_EXECUTABLE=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-bazgcllrutlc3n5wddrtyh6hm3ok4emv/bin/analyze" "-DCONFIG_FILE=soap.xml" "-DOUTPUT_DATA=output_data.exo" "-DGOLD_DATA=/projects/NT_Morph/morphormtests/AD_Elastic_Tet4/gold_data.exo" "-DDIFF_CONF=/projects/NT_Morph/morphormtests/AD_Elastic_Tet4/exo.diff" "-DDIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-P" "/projects/NT_Morph/morphormtests/tools/compare.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/AD_Elastic_Tet4
"AD_Elastic_Tet4_regression" start time: Mar 05 05:40 MST
Output:
----------------------------------------------------------
Teuchos::GlobalMPISession::GlobalMPISession(): started processor with name strallc and rank 0!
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
             time for reordering:   0.438108 s

TachoSolver: Analyze Linear System
==================================
Summary: SymbolicFactorize
==========================
  Time
             time for symbolic factorization:                   0.022373 s
             time for allocation of supernode data structure:   0.655268 s
             time for additional calculations:                  0.000603 s
             total time spent:                                  0.678244 s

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
Summary: LevelSetTools-Variant-2 (InitializeCholesky)
======================================================
  Time
             time for initialization:                           0.047003 s
             time for compute mode classification:              0.000318 s
             total time spent:                                  0.047321 s

  Memory
             workspace allocated for solve:                      640.140 MB
             peak memory used:                                   640.140 MB

  Compute Mode in Factorize with a Threshold(64)
             # of subproblems using device functions:            201
             # of subproblems using team functions:            14813
             total # of subproblems:                           15014

  Compute Mode in Solve with a Threshold(128)
             # of subproblems using device functions:             80
             # of subproblems using team functions:            14934
             total # of subproblems:                           15014

Summary: CreateStream :   8
===========================
TachoSolver: Factorize Cholesky
===============================
Summary: LevelSetTools-Variant-2 (CholeskyFactorize)
=====================================================
  Time
             time for copying A into supernodes:                0.001832 s
             time for numeric factorization:                    1.057427 s
             total time spent:                                  1.059259 s

  Memory
             memory used in factorization:                       640.140 MB
             peak memory used in factorization:                 1067.745 MB

  FLOPs
             gflop   for numeric factorization:                  149.194 GFLOP
             gflop/s for numeric factorization:                  141.091 GFLOP/s

  Kernels
             # of kernels launching:                              78

TachoSolver: Solve Cholesky
===========================
Summary: LevelSetTools-Variant-2 (Cholesky Solve:   1)
=======================================================
  Time
             time for extra work e.g.,copy rhs:                 0.000909 s
             time for numeric solve:                            0.009186 s
             total time spent:                                  0.010095 s
  Memory
             memory used in solve:                               641.162 MB

  Kernels
             # of kernels launching:                             156

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.245522e-06	Residual norm: 3.174853e-02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.245522e-06	Residual norm: 1.413980e-14



REPORT: State data not provided by physics so not written to output file.
TachoSolver: Release
====================
Summary: LevelSetTools-Variant-2 (Release)
===========================================
  Memory
             memory used now:                                      0.000 MB
             peak memory used:                                  1067.745 MB


   *****************************************************************
              EXODIFF	(Version: 3.26) Modified: 2023-05-01
              Authors:  Richard Drake, rrdrake@sandia.gov           
                        Greg Sjaardema, gdsjaar@sandia.gov          
              Run on    2024/03/05   05:40:14 MST
   *****************************************************************

Reading first file ... 
Reading second file ... 
  FILE 1: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/AD_Elastic_Tet4/output_data.exo
   Title: Analyze output
          Dim = 3, Nodes = 37014, Elements = 202560, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 3, Element = 0, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  FILE 2: /projects/NT_Morph/morphormtests/AD_Elastic_Tet4/gold_data.exo
   Title: cubit(soap.exo): 11/10/2021: 09:44:52
          Dim = 3, Nodes = 37014, Elements = 202560, Faces = 0, Edges = 0
          Element Blocks = 1, Face Blocks = 0, Edge Blocks = 0, Nodesets = 1, Sidesets = 1
    Vars: Global = 0, Nodal = 4, Element = 0, Face = 0, Edge = 0, Nodeset = 0, Sideset = 0, Times = 1

  COMMAND FILE: /projects/NT_Morph/morphormtests/AD_Elastic_Tet4/exo.diff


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
Test time =   4.94 sec
----------------------------------------------------------
Test Passed.
"AD_Elastic_Tet4_regression" end time: Mar 05 05:40 MST
"AD_Elastic_Tet4_regression" time elapsed: 00:00:04
----------------------------------------------------------

3/37 Testing: Analyze_CompMin3D_Restart_OC
3/37 Test: Analyze_CompMin3D_Restart_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_Restart_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Restart_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_Restart_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_Restart_OC
"Analyze_CompMin3D_Restart_OC" start time: Mar 05 05:40 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_Restart_OC/mpirun.source
Mesh Name: initialguess.exo
Reading in input Mesh...
PerceptMesh:: opening initialguess.exo
Kokkos::Cuda::Cuda instance constructor : ERROR device not initialized

Backtrace:
[0x7f6654ef48e9] Kokkos::Impl::save_stacktrace()
[0x7f6654eeb18e] Kokkos::Impl::traceback_callstack(std::ostream&)
[0x7f6654eeb1bf] Kokkos::Impl::host_abort(char const*)
[0x7f6654efcb4d] Kokkos::Impl::CudaInternal::verify_is_initialized(char const*) const
[0x7f6654eff033] Kokkos::Cuda::Cuda()
[0x7f66530f02d8] 
[0x7f66530f0e50] stk::io::process_nodeblocks(Ioss::Region&, stk::mesh::MetaData&)
[0x7f6653111acd] stk::io::StkMeshIoBroker::create_input_mesh()
[0x7f66566a475a] percept::PerceptMesh::read_metaDataNoCommit(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)
[0x7f66566c4a38] percept::PerceptMesh::open(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)
[0x562ae97482d9] 
[0x562ae97419ae] 
[0x7f6654229d90] 
[0x7f6654229e40] __libc_start_main
[0x562ae97432f5] 
[strallc:2556275] *** Process received signal ***
[strallc:2556275] Signal: Aborted (6)
[strallc:2556275] Signal code:  (-6)
[strallc:2556275] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6654242520]
[strallc:2556275] [ 1] /lib/x86_64-linux-gnu/libc.so.6(pthread_kill+0x12c)[0x7f66542969fc]
[strallc:2556275] [ 2] /lib/x86_64-linux-gnu/libc.so.6(raise+0x16)[0x7f6654242476]
[strallc:2556275] [ 3] /lib/x86_64-linux-gnu/libc.so.6(abort+0xd3)[0x7f66542287f3]
[strallc:2556275] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libkokkoscore.so.15(+0x541c4)[0x7f6654eeb1c4]
[strallc:2556275] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libkokkoscore.so.15(_ZNK6Kokkos4Impl12CudaInternal21verify_is_initializedEPKc+0x8d)[0x7f6654efcb4d]
[strallc:2556275] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libkokkoscore.so.15(_ZN6Kokkos4CudaC1Ev+0x73)[0x7f6654eff033]
[strallc:2556275] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libstk_io.so.15(+0xf02d8)[0x7f66530f02d8]
[strallc:2556275] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libstk_io.so.15(_ZN3stk2io18process_nodeblocksERN4Ioss6RegionERNS_4mesh8MetaDataE+0x50)[0x7f66530f0e50]
[strallc:2556275] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libstk_io.so.15(_ZN3stk2io15StkMeshIoBroker17create_input_meshEv+0x22d)[0x7f6653111acd]
[strallc:2556275] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libpercept.so.15(_ZN7percept11PerceptMesh21read_metaDataNoCommitERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEES8_+0x115a)[0x7f66566a475a]
[strallc:2556275] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/lib/libpercept.so.15(_ZN7percept11PerceptMesh4openERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEES8_+0x2b8)[0x7f66566c4a38]
[strallc:2556275] [12] /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/prune/prune_and_refine(+0x362d9)[0x562ae97482d9]
[strallc:2556275] [13] /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/prune/prune_and_refine(+0x2f9ae)[0x562ae97419ae]
[strallc:2556275] [14] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6654229d90]
[strallc:2556275] [15] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6654229e40]
[strallc:2556275] [16] /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/prune/prune_and_refine(+0x312f5)[0x562ae97432f5]
[strallc:2556275] *** End of error message ***
--------------------------------------------------------------------------
prterun noticed that process rank 0 with PID 2556275 on node strallc exited on
signal 6 (Aborted).
--------------------------------------------------------------------------

CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.54 sec
----------------------------------------------------------
Test Failed.
"Analyze_CompMin3D_Restart_OC" end time: Mar 05 05:40 MST
"Analyze_CompMin3D_Restart_OC" time elapsed: 00:00:01
----------------------------------------------------------

4/37 Testing: Analyze_MassProp3D_MMA
4/37 Test: Analyze_MassProp3D_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_MassProp3D_MMA/mpirun.source" "-DTEST_NAME=Analyze_MassProp3D_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_MassProp3D_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_MassProp3D_MMA
"Analyze_MassProp3D_MMA" start time: Mar 05 05:40 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_MassProp3D_MMA/mpirun.source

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
0         1        4.334762e+02   1.395703e+01   5.000000e-02   4.000000e-01  1.797693e+308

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
1         2        2.715894e+02   1.948398e+01  -5.944925e-02   6.000000e-01   1.618868e+02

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
2         3        1.349664e+02   8.641021e+00  -5.054698e-02   3.132556e-01   1.366230e+02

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
3         4        1.896014e+02   2.690578e+01  -6.540507e-02   3.474736e-01   5.463503e+01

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
4         5        1.486624e+02   9.597862e+00  -7.006589e-02   4.260117e-01   4.093902e+01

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
5         6        8.802670e+01   9.784977e+00  -6.976071e-02   3.929420e-01   6.063569e+01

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
6         7        6.828444e+01   5.205739e+00  -5.330860e-02   3.662350e-01   1.974226e+01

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
7         8        4.077081e+01   2.667861e+00  -4.805996e-02   4.469290e-01   2.751362e+01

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
8         9        2.863786e+01   1.859937e+00  -2.926975e-02   3.921919e-01   1.213296e+01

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
9        10        2.276793e+01   1.253265e+00  -1.806900e-02   3.208614e-01   5.869927e+00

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
10        11        1.962920e+01   1.054027e+00  -8.654983e-03   3.128224e-01   3.138731e+00

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_MassProp3D_MMA/Analyze_MassProp3D_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_MassProp3D_MMA/Analyze_MassProp3D_MMA.ref.exo
<end of output>
Test time = 100.67 sec
----------------------------------------------------------
Test Passed.
"Analyze_MassProp3D_MMA" end time: Mar 05 05:41 MST
"Analyze_MassProp3D_MMA" time elapsed: 00:01:40
----------------------------------------------------------

5/37 Testing: Analyze_CompMin2D_OC
5/37 Test: Analyze_CompMin2D_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin2D_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin2D_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin2D_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin2D_OC
"Analyze_CompMin2D_OC" start time: Mar 05 05:41 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin2D_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin2D_OC/Analyze_CompMin2D_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin2D_OC/Analyze_CompMin2D_OC.ref.exo
<end of output>
Test time =   7.17 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin2D_OC" end time: Mar 05 05:42 MST
"Analyze_CompMin2D_OC" time elapsed: 00:00:07
----------------------------------------------------------

6/37 Testing: Analyze_CompMin3D_2Load_OC
6/37 Test: Analyze_CompMin3D_2Load_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2Load_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2Load_OC
"Analyze_CompMin3D_2Load_OC" start time: Mar 05 05:42 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2Load_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2Load_OC/Analyze_CompMin3D_2Load_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2Load_OC/Analyze_CompMin3D_2Load_OC.ref.exo
<end of output>
Test time =  33.80 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2Load_OC" end time: Mar 05 05:42 MST
"Analyze_CompMin3D_2Load_OC" time elapsed: 00:00:33
----------------------------------------------------------

7/37 Testing: Analyze_CompMin3D_MultiBlock_OC
7/37 Test: Analyze_CompMin3D_MultiBlock_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_MultiBlock_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_MultiBlock_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_MultiBlock_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_MultiBlock_OC
"Analyze_CompMin3D_MultiBlock_OC" start time: Mar 05 05:42 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_MultiBlock_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_MultiBlock_OC/Analyze_CompMin3D_MultiBlock_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_MultiBlock_OC/Analyze_CompMin3D_MultiBlock_OC.ref.exo
<end of output>
Test time =   6.89 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_MultiBlock_OC" end time: Mar 05 05:42 MST
"Analyze_CompMin3D_MultiBlock_OC" time elapsed: 00:00:06
----------------------------------------------------------

8/37 Testing: Analyze_CompMin3D_Orthotropic_OC
8/37 Test: Analyze_CompMin3D_Orthotropic_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_Orthotropic_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_Orthotropic_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_Orthotropic_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_Orthotropic_OC
"Analyze_CompMin3D_Orthotropic_OC" start time: Mar 05 05:42 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_Orthotropic_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_Orthotropic_OC/Analyze_CompMin3D_Orthotropic_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_Orthotropic_OC/Analyze_CompMin3D_Orthotropic_OC.ref.exo
<end of output>
Test time =  31.62 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_Orthotropic_OC" end time: Mar 05 05:43 MST
"Analyze_CompMin3D_Orthotropic_OC" time elapsed: 00:00:31
----------------------------------------------------------

9/37 Testing: Analyze_CompMin3D_2_constraints_KSAL
9/37 Test: Analyze_CompMin3D_2_constraints_KSAL
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2_constraints_KSAL" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2_constraints_KSAL" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2_constraints_KSAL
"Analyze_CompMin3D_2_constraints_KSAL" start time: Mar 05 05:43 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2_constraints_KSAL/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2_constraints_KSAL/Analyze_CompMin3D_2_constraints_KSAL.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2_constraints_KSAL/Analyze_CompMin3D_2_constraints_KSAL.ref.exo
<end of output>
Test time =  58.59 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2_constraints_KSAL" end time: Mar 05 05:44 MST
"Analyze_CompMin3D_2_constraints_KSAL" time elapsed: 00:00:58
----------------------------------------------------------

10/37 Testing: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test: Analyze_CompMin3D_2Loads_1Performer_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source" "-DTEST_NAME=Analyze_CompMin3D_2Loads_1Performer_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC
"Analyze_CompMin3D_2Loads_1Performer_OC" start time: Mar 05 05:44 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/Analyze_CompMin3D_2Loads_1Performer_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_CompMin3D_2Loads_1Performer_OC/Analyze_CompMin3D_2Loads_1Performer_OC.ref.exo
<end of output>
Test time =   7.12 sec
----------------------------------------------------------
Test Passed.
"Analyze_CompMin3D_2Loads_1Performer_OC" end time: Mar 05 05:44 MST
"Analyze_CompMin3D_2Loads_1Performer_OC" time elapsed: 00:00:07
----------------------------------------------------------

11/37 Testing: Analyze_DisplacementCriterion_MMA
11/37 Test: Analyze_DisplacementCriterion_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_DisplacementCriterion_MMA/mpirun.source" "-DTEST_NAME=Analyze_DisplacementCriterion_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_DisplacementCriterion_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_DisplacementCriterion_MMA
"Analyze_DisplacementCriterion_MMA" start time: Mar 05 05:44 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_DisplacementCriterion_MMA/mpirun.source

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
1         2        2.721861e+01   3.505672e-01   1.348929e-01   2.836818e-01   2.781387e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        2.565371e+01   3.505672e-01  -7.656546e-03   2.336747e-01   1.564904e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.411318e+01   3.505672e-01  -2.120921e-02   2.591030e-01   1.540527e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.315288e+01   3.505672e-01  -1.402776e-02   2.130424e-01   9.603000e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        2.247304e+01   3.505672e-01  -1.330295e-02   2.098258e-01   6.798448e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        2.192496e+01   3.505672e-01  -1.242027e-02   2.172286e-01   5.480734e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        2.142555e+01   3.505672e-01  -1.921484e-02   1.907194e-01   4.994175e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        2.069684e+01   3.505672e-01  -2.942336e-02   1.901482e-01   7.287040e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.980992e+01   3.505672e-01  -2.812762e-02   2.041265e-01   8.869255e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.888292e+01   3.505672e-01  -2.464290e-02   1.912572e-01   9.269936e-01

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_DisplacementCriterion_MMA/Analyze_DisplacementCriterion_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_DisplacementCriterion_MMA/Analyze_DisplacementCriterion_MMA.ref.exo
CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake:63 (message):
  Test failed


<end of output>
Test time = 776.61 sec
----------------------------------------------------------
Test Failed.
"Analyze_DisplacementCriterion_MMA" end time: Mar 05 05:57 MST
"Analyze_DisplacementCriterion_MMA" time elapsed: 00:12:56
----------------------------------------------------------

12/37 Testing: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test: Analyze_FixedBlocks_NoEnforceBounds_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_NoEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC
"Analyze_FixedBlocks_NoEnforceBounds_OC" start time: Mar 05 05:57 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator FixedBlocks.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/Analyze_FixedBlocks_NoEnforceBounds_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_FixedBlocks_NoEnforceBounds_OC/Analyze_FixedBlocks_NoEnforceBounds_OC.ref.exo
<end of output>
Test time =  73.01 sec
----------------------------------------------------------
Test Passed.
"Analyze_FixedBlocks_NoEnforceBounds_OC" end time: Mar 05 05:58 MST
"Analyze_FixedBlocks_NoEnforceBounds_OC" time elapsed: 00:01:13
----------------------------------------------------------

13/37 Testing: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test: Analyze_FixedBlocks_DefaultEnforceBounds_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source" "-DTEST_NAME=Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator FixedBlocks.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" start time: Mar 05 05:58 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator FixedBlocks.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/Analyze_FixedBlocks_DefaultEnforceBounds_OC.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_FixedBlocks_DefaultEnforceBounds_OC/Analyze_FixedBlocks_DefaultEnforceBounds_OC.ref.exo
<end of output>
Test time =  73.15 sec
----------------------------------------------------------
Test Passed.
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" end time: Mar 05 05:59 MST
"Analyze_FixedBlocks_DefaultEnforceBounds_OC" time elapsed: 00:01:13
----------------------------------------------------------

14/37 Testing: Analyze_Helmholtz3D_Projection_OC
14/37 Test: Analyze_Helmholtz3D_Projection_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_Projection_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_Projection_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Helmholtz3D_Projection_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_Projection_OC
"Analyze_Helmholtz3D_Projection_OC" start time: Mar 05 05:59 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Using default value of "topology" for parameter "optimization_type" because it was not set. Context: Optimization Parameters
INFO: Using default value of "true" for parameter "filter_in_engine" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "enforce_bounds" because it was not set. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Parameter "filter_service" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_Projection_OC/mpirun.source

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
prterun noticed that process rank 2 with PID 2557552 on node strallc exited on
signal 11 (Segmentation fault).
--------------------------------------------------------------------------

CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.93 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_Projection_OC" end time: Mar 05 05:59 MST
"Analyze_Helmholtz3D_Projection_OC" time elapsed: 00:00:01
----------------------------------------------------------

15/37 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test: Analyze_Helmholtz3D_SurfaceLengthScale_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" start time: Mar 05 05:59 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_OC/mpirun.source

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
prterun noticed that process rank 2 with PID 2557581 on node strallc exited on
signal 11 (Segmentation fault).
--------------------------------------------------------------------------

CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   2.92 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" end time: Mar 05 05:59 MST
"Analyze_Helmholtz3D_SurfaceLengthScale_OC" time elapsed: 00:00:02
----------------------------------------------------------

16/37 Testing: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source" "-DTEST_NAME=Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" start time: Mar 05 05:59 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC/mpirun.source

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
prterun noticed that process rank 2 with PID 2557610 on node strallc exited on
signal 11 (Segmentation fault).
--------------------------------------------------------------------------

CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   2.72 sec
----------------------------------------------------------
Test Failed.
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" end time: Mar 05 05:59 MST
"Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC" time elapsed: 00:00:02
----------------------------------------------------------

17/37 Testing: Analyze_Uncertain_Load_OC
17/37 Test: Analyze_Uncertain_Load_OC
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Uncertain_Load_OC/mpirun.source" "-DTEST_NAME=Analyze_Uncertain_Load_OC" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Uncertain_Load_OC" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Uncertain_Load_OC
"Analyze_Uncertain_Load_OC" start time: Mar 05 05:59 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Uncertain_Load_OC/mpirun.source
--------------------------------------------------------------------------
prterun detected that one or more processes exited with non-zero status,
thus causing the job to be terminated. The first process to do so was:

   Process name: [prterun-strallc-2557631@1,3] Exit code:    1
--------------------------------------------------------------------------

CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.67 sec
----------------------------------------------------------
Test Failed.
"Analyze_Uncertain_Load_OC" end time: Mar 05 05:59 MST
"Analyze_Uncertain_Load_OC" time elapsed: 00:00:01
----------------------------------------------------------

18/37 Testing: Analyze_Thermal_Opt_MMA
18/37 Test: Analyze_Thermal_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Thermal_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Thermal_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Thermal_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Thermal_Opt_MMA
"Analyze_Thermal_Opt_MMA" start time: Mar 05 05:59 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Thermal_Opt_MMA/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_Thermal_Opt_MMA/Analyze_Thermal_Opt_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_Thermal_Opt_MMA/Analyze_Thermal_Opt_MMA.ref.exo
<end of output>
Test time =  63.61 sec
----------------------------------------------------------
Test Passed.
"Analyze_Thermal_Opt_MMA" end time: Mar 05 06:00 MST
"Analyze_Thermal_Opt_MMA" time elapsed: 00:01:03
----------------------------------------------------------

19/37 Testing: Analyze_Tmech_Opt_MMA
19/37 Test: Analyze_Tmech_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Tmech_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Tmech_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Tmech_Opt_MMA
"Analyze_Tmech_Opt_MMA" start time: Mar 05 06:00 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Tmech_Opt_MMA/mpirun.source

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
0         1        1.696805e+01   2.984103e+00  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        7.113206e+00   8.151998e-01   1.022829e-02   8.000000e-01   9.854846e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        4.291736e+00   4.349912e-01  -1.726395e-02   2.551721e-01   2.821469e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.381939e+00   1.996684e-01  -1.326349e-02   2.249009e-01   1.909798e+00

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        1.603775e+00   1.175349e-01  -8.521274e-03   2.322507e-01   7.781640e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        1.218996e+00   8.186091e-02  -6.454115e-03   2.127477e-01   3.847787e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.030620e+00   6.562360e-02  -4.078602e-03   2.309889e-01   1.883760e-01

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        9.370445e-01   5.801538e-02  -2.566756e-03   2.068586e-01   9.357555e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        8.856698e-01   5.415126e-02  -1.599225e-03   2.045292e-01   5.137468e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        8.554811e-01   5.176949e-02  -1.114430e-03   2.187580e-01   3.018876e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        8.378129e-01   5.027783e-02  -7.304729e-04   2.137841e-01   1.766812e-02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        8.279585e-01   4.932713e-02  -4.594300e-04   2.190431e-01   9.854469e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        8.228689e-01   4.878311e-02  -2.603845e-04   2.098154e-01   5.089576e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        8.200057e-01   4.845600e-02  -1.728247e-04   2.110842e-01   2.863165e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        8.179351e-01   4.821381e-02  -1.151351e-04   1.903635e-01   2.070684e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        8.164993e-01   4.803603e-02  -8.545588e-05   1.712793e-01   1.435781e-03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        8.155263e-01   4.790752e-02  -6.187472e-05   1.955261e-01   9.729328e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        8.149276e-01   4.781568e-02  -4.513957e-05   1.864341e-01   5.987557e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        8.145599e-01   4.774594e-02  -3.491938e-05   1.818746e-01   3.677062e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        8.143420e-01   4.769436e-02  -2.914117e-05   1.688296e-01   2.178378e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        8.142010e-01   4.765580e-02  -2.468973e-05   1.543691e-01   1.410094e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        8.140894e-01   4.762689e-02  -1.721734e-05   1.977098e-01   1.116503e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        8.139789e-01   4.760457e-02  -1.318826e-05   1.790572e-01   1.104999e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        8.138617e-01   4.758421e-02  -9.880036e-06   1.823329e-01   1.171435e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        8.137436e-01   4.756853e-02  -8.379816e-06   1.694717e-01   1.181431e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        8.136352e-01   4.755697e-02  -8.005827e-06   2.171685e-01   1.084251e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
26        27        8.135291e-01   4.754541e-02  -7.825886e-06   2.468517e-01   1.060619e-04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
27        28        8.134906e-01   4.753871e-02  -5.280604e-06   2.090688e-01   3.851630e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
28        29        8.134751e-01   4.753256e-02  -5.152263e-06   2.701496e-01   1.545454e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
29        30        8.134258e-01   4.752403e-02  -5.045973e-06   3.631208e-01   4.931964e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
30        31        8.133988e-01   4.751708e-02  -3.673601e-06   2.728096e-01   2.705990e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
31        32        8.133819e-01   4.751394e-02  -2.410470e-06   2.920356e-01   1.682377e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
32        33        8.133665e-01   4.751336e-02  -2.134173e-06   2.818678e-01   1.542018e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
33        34        8.133777e-01   4.751318e-02  -1.763694e-06   3.385119e-01   1.121545e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
34        35        8.134030e-01   4.751140e-02  -1.432213e-06   2.576472e-01   2.524715e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
35        36        8.134194e-01   4.750893e-02  -1.354158e-06   3.615439e-01   1.642646e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
36        37        8.134523e-01   4.751196e-02  -6.158999e-07   2.282542e-01   3.285891e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
37        38        8.134760e-01   4.751519e-02  -4.823134e-07   1.396031e-01   2.369040e-05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
38        39        8.134823e-01   4.751677e-02  -3.371342e-07   1.658774e-01   6.322551e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
39        40        8.134833e-01   4.751788e-02  -2.043413e-07   1.593925e-01   1.007454e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
40        41        8.134895e-01   4.751995e-02  -1.087071e-07   1.023199e-01   6.198124e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
41        42        8.134917e-01   4.752123e-02  -8.866242e-08   1.314437e-01   2.200533e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
42        43        8.134852e-01   4.752172e-02  -8.970255e-08   1.489853e-01   6.521125e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
43        44        8.134795e-01   4.752202e-02  -6.682772e-08   1.502139e-01   5.628856e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
44        45        8.134769e-01   4.752242e-02  -4.525469e-08   1.354510e-01   2.635215e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
45        46        8.134760e-01   4.752276e-02  -2.289943e-08   9.280778e-02   8.518993e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
46        47        8.134762e-01   4.752305e-02  -1.017437e-08   6.847209e-02   1.617717e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
47        48        8.134765e-01   4.752310e-02  -4.135309e-09   5.347517e-02   2.860832e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
48        49        8.134777e-01   4.752335e-02   3.170360e-10   3.677646e-02   1.209590e-06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
49        50        8.134773e-01   4.752327e-02  -4.765975e-10   3.054161e-02   3.970289e-07

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
50        51        8.134772e-01   4.752323e-02   3.236456e-09   2.256238e-02   7.710240e-08

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_Tmech_Opt_MMA/Analyze_Tmech_Opt_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_Tmech_Opt_MMA/Analyze_Tmech_Opt_MMA.ref.exo
<end of output>
Test time = 403.92 sec
----------------------------------------------------------
Test Passed.
"Analyze_Tmech_Opt_MMA" end time: Mar 05 06:07 MST
"Analyze_Tmech_Opt_MMA" time elapsed: 00:06:43
----------------------------------------------------------

20/37 Testing: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test: Analyze_Tmech_PNorm_Opt_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source" "-DTEST_NAME=Analyze_Tmech_PNorm_Opt_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Tmech_PNorm_Opt_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Tmech_PNorm_Opt_MMA
"Analyze_Tmech_PNorm_Opt_MMA" start time: Mar 05 06:07 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Tmech_PNorm_Opt_MMA/mpirun.source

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
0         1        3.854792e+06   1.524987e+06  -6.078471e-15   2.000000e-01  1.797693e+308

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
1         2        3.695379e+06   5.924128e+05  -8.760253e-02   8.000000e-01   1.594136e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
2         3        2.666127e+06   2.324331e+05  -7.570396e-02   4.293875e-01   1.029251e+06

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
3         4        2.234248e+06   1.174167e+05  -5.186014e-02   4.999868e-01   4.318800e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
4         5        2.180890e+06   1.986125e+05  -5.675114e-02   4.999907e-01   5.335745e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
5         6        1.971565e+06   1.463164e+05  -4.259225e-02   4.998827e-01   2.093255e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
6         7        1.900071e+06   1.907532e+05  -3.439453e-02   4.999955e-01   7.149354e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
7         8        1.706877e+06   1.196235e+05  -2.939299e-02   4.999908e-01   1.931939e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
8         9        1.675255e+06   1.856265e+05  -2.293476e-02   4.999871e-01   3.162205e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
9        10        1.618025e+06   1.434908e+05  -2.641966e-02   4.999906e-01   5.723032e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
10        11        1.563302e+06   1.106754e+05  -2.183250e-02   4.999934e-01   5.472314e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
11        12        1.441060e+06   9.268314e+04  -1.803540e-02   4.999783e-01   1.222420e+05

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
12        13        1.366134e+06   8.608352e+04  -1.317528e-02   4.999907e-01   7.492609e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
13        14        1.306758e+06   7.539333e+04  -1.003939e-02   4.999878e-01   5.937582e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
14        15        1.268550e+06   1.046482e+05  -9.156900e-03   4.999882e-01   3.820790e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
15        16        1.231631e+06   8.230996e+04  -9.527407e-03   4.999941e-01   3.691919e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
16        17        1.163295e+06   7.102717e+04  -1.001392e-02   4.999826e-01   6.833578e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
17        18        1.086086e+06   5.281175e+04  -5.920770e-03   4.999316e-01   7.720838e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
18        19        1.029336e+06   5.205901e+04  -4.283653e-03   4.550552e-01   5.675095e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
19        20        9.784194e+05   4.488214e+04  -3.641362e-03   4.998877e-01   5.091607e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
20        21        9.270399e+05   4.336797e+04  -3.141545e-03   3.838566e-01   5.137956e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
21        22        8.786994e+05   4.129376e+04  -2.674553e-03   4.139552e-01   4.834047e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
22        23        8.331485e+05   3.958109e+04  -2.499638e-03   4.768235e-01   4.555091e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
23        24        7.916944e+05   3.796700e+04  -2.224366e-03   3.861645e-01   4.145415e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
24        25        7.551429e+05   3.667047e+04  -2.015253e-03   4.999384e-01   3.655146e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
25        26        7.229667e+05   3.514482e+04  -1.794479e-03   4.341506e-01   3.217622e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
26        27        6.925687e+05   3.365664e+04  -1.719605e-03   4.112477e-01   3.039792e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
27        28        6.639018e+05   3.256454e+04  -1.678240e-03   4.998909e-01   2.866699e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
28        29        6.374464e+05   3.130702e+04  -1.641368e-03   4.090225e-01   2.645537e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
29        30        6.183465e+05   3.663636e+04  -1.812454e-03   4.999432e-01   1.909990e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
30        31        6.199317e+05   5.274806e+04  -4.050461e-03   4.999936e-01   1.585196e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
31        32        6.362258e+05   7.029564e+04  -8.157200e-03   4.999978e-01   1.629416e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
32        33        6.071068e+05   4.371489e+04  -1.003593e-02   4.999989e-01   2.911904e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
33        34        5.938125e+05   7.168599e+04  -8.267247e-03   4.999967e-01   1.329426e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
34        35        6.140597e+05   1.558130e+05  -9.474432e-03   4.999993e-01   2.024720e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
35        36        5.392359e+05   3.602123e+04  -9.287646e-03   4.999998e-01   7.482381e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
36        37        5.048870e+05   3.878470e+04  -6.372558e-03   4.999955e-01   3.434890e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
37        38        4.834445e+05   3.632157e+04  -4.818981e-03   4.999990e-01   2.144252e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
38        39        4.612341e+05   2.741525e+04  -3.521718e-03   4.999987e-01   2.221042e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
39        40        4.441905e+05   2.639621e+04  -2.571590e-03   4.999845e-01   1.704359e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
40        41        4.301327e+05   2.438620e+04  -1.764408e-03   4.999933e-01   1.405781e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
41        42        4.182182e+05   2.310375e+04  -1.353781e-03   4.999596e-01   1.191445e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
42        43        4.081584e+05   2.243301e+04  -9.649170e-04   4.419423e-01   1.005981e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
43        44        3.997079e+05   2.168984e+04  -7.573064e-04   2.805336e-01   8.450480e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
44        45        3.922639e+05   2.123187e+04  -6.976500e-04   3.266810e-01   7.444069e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
45        46        3.853456e+05   2.081462e+04  -6.834846e-04   3.289828e-01   6.918287e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
46        47        3.787316e+05   2.042488e+04  -6.726471e-04   3.069391e-01   6.613954e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
47        48        3.723001e+05   2.003672e+04  -6.370227e-04   3.165058e-01   6.431523e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
48        49        3.659856e+05   1.966559e+04  -6.386316e-04   3.359377e-01   6.314495e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
49        50        3.599712e+05   1.932999e+04  -6.230932e-04   3.606025e-01   6.014399e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
50        51        3.542890e+05   1.899729e+04  -6.012199e-04   4.327346e-01   5.682171e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
51        52        3.489083e+05   1.867345e+04  -5.867024e-04   3.244149e-01   5.380762e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
52        53        3.436061e+05   1.835475e+04  -5.848217e-04   4.237329e-01   5.302178e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
53        54        3.384575e+05   1.801471e+04  -6.190719e-04   4.559699e-01   5.148647e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
54        55        3.329365e+05   1.764091e+04  -7.126768e-04   4.999648e-01   5.520943e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
55        56        3.274189e+05   1.729498e+04  -6.971256e-04   4.992958e-01   5.517637e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
56        57        3.224124e+05   1.697430e+04  -6.549876e-04   4.579389e-01   5.006437e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
57        58        3.177211e+05   1.666236e+04  -5.848212e-04   4.983310e-01   4.691360e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
58        59        3.131894e+05   1.636651e+04  -5.699180e-04   4.782506e-01   4.531703e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
59        60        3.086849e+05   1.608503e+04  -5.647268e-04   4.994306e-01   4.504430e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
60        61        3.041130e+05   1.580355e+04  -5.586901e-04   4.998061e-01   4.571910e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
61        62        2.998692e+05   1.556040e+04  -5.135710e-04   4.996068e-01   4.243867e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
62        63        2.959990e+05   1.535232e+04  -5.094374e-04   4.996397e-01   3.870163e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
63        64        2.919427e+05   1.513587e+04  -5.386259e-04   4.997428e-01   4.056352e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
64        65        2.879085e+05   1.491530e+04  -5.099872e-04   4.998284e-01   4.034121e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
65        66        2.840428e+05   1.467599e+04  -4.846982e-04   4.998350e-01   3.865761e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
66        67        2.801615e+05   1.450433e+04  -4.951814e-04   4.997017e-01   3.881260e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
67        68        2.762268e+05   1.431451e+04  -5.102232e-04   4.997292e-01   3.934761e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
68        69        2.721438e+05   1.414743e+04  -5.304332e-04   4.999159e-01   4.082983e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
69        70        2.679279e+05   1.397614e+04  -5.659722e-04   4.998561e-01   4.215839e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
70        71        2.633144e+05   1.377862e+04  -6.200730e-04   4.998444e-01   4.613501e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
71        72        2.582976e+05   1.356814e+04  -6.784800e-04   4.998843e-01   5.016837e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
72        73        2.530169e+05   1.335959e+04  -7.423457e-04   4.999663e-01   5.280666e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
73        74        2.478012e+05   1.303602e+04  -7.526735e-04   4.999687e-01   5.215694e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
74        75        2.429756e+05   1.283324e+04  -7.421555e-04   4.998972e-01   4.825640e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
75        76        2.386987e+05   1.256229e+04  -7.527797e-04   4.999562e-01   4.276936e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
76        77        2.357018e+05   1.258062e+04  -8.304162e-04   4.999700e-01   2.996889e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
77        78        2.338305e+05   1.322616e+04  -1.129417e-03   4.999870e-01   1.871315e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
78        79        2.447939e+05   1.489471e+04  -1.999019e-03   4.999958e-01   1.096349e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
79        80        2.332059e+05   1.324549e+04  -2.760373e-03   4.999940e-01   1.158805e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
80        81        2.688336e+05   4.101416e+04  -2.572239e-03   4.999894e-01   3.562771e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
81        82        2.817659e+05   2.177575e+04  -8.904307e-03   4.999987e-01   1.293230e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
82        83        2.568538e+05   2.124648e+04  -7.487132e-03   4.999979e-01   2.491210e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
83        84        2.465288e+05   1.646901e+04  -5.167178e-03   4.999958e-01   1.032501e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
84        85        2.360229e+05   1.468337e+04  -4.231629e-03   4.999966e-01   1.050587e+04

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
85        86        2.284495e+05   1.286459e+04  -2.220514e-03   4.999933e-01   7.573463e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
86        87        2.224942e+05   1.201759e+04  -1.512739e-03   4.999931e-01   5.955240e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
87        88        2.194923e+05   1.179925e+04  -6.128770e-04   4.999663e-01   3.001886e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
88        89        2.173373e+05   1.172078e+04  -6.940850e-04   4.999679e-01   2.155020e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
89        90        2.156697e+05   1.159911e+04  -5.328475e-04   4.999716e-01   1.667644e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
90        91        2.139088e+05   1.151435e+04  -5.127875e-04   4.999626e-01   1.760861e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
91        92        2.124134e+05   1.143409e+04  -3.202604e-04   4.999452e-01   1.495378e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
92        93        2.111739e+05   1.138175e+04  -2.789508e-04   4.999172e-01   1.239560e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
93        94        2.100730e+05   1.132883e+04  -2.284523e-04   4.996488e-01   1.100844e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
94        95        2.090271e+05   1.127776e+04  -2.327118e-04   3.373540e-01   1.045951e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
95        96        2.079906e+05   1.123310e+04  -2.219078e-04   3.148501e-01   1.036461e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
96        97        2.069741e+05   1.119796e+04  -2.218643e-04   2.299766e-01   1.016494e+03

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
97        98        2.059783e+05   1.115916e+04  -2.194648e-04   2.365528e-01   9.958676e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
98        99        2.050192e+05   1.111157e+04  -2.146772e-04   2.364048e-01   9.590326e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
99       100        2.040732e+05   1.107350e+04  -2.171769e-04   2.116813e-01   9.460550e+02

Iter   F-count          F(X)        Norm(F')         H1(X)        abs(dX)        abs(dF)
100       101        2.031433e+05   1.104349e+04  -2.164909e-04   1.969695e-01   9.298895e+02

EPU was skipped becasue there is only one file part.
Running the command:
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_Tmech_PNorm_Opt_MMA/Analyze_Tmech_PNorm_Opt_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_Tmech_PNorm_Opt_MMA/Analyze_Tmech_PNorm_Opt_MMA.ref.exo
<end of output>
Test time = 787.77 sec
----------------------------------------------------------
Test Passed.
"Analyze_Tmech_PNorm_Opt_MMA" end time: Mar 05 06:20 MST
"Analyze_Tmech_PNorm_Opt_MMA" time elapsed: 00:13:07
----------------------------------------------------------

21/37 Testing: Analyze_VolAvgTensile_MMA
21/37 Test: Analyze_VolAvgTensile_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_VolAvgTensile_MMA/mpirun.source" "-DTEST_NAME=Analyze_VolAvgTensile_MMA" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_VolAvgTensile_MMA" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_VolAvgTensile_MMA
"Analyze_VolAvgTensile_MMA" start time: Mar 05 06:20 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
INFO: Parameter "filter_heaviside_scale" was not set and there is no default value specified. Downstream applications depending on this parameter will use whatever default they have for it. Context: Optimization Parameters
INFO: Using default value of "0" for parameter "restart_iteration" because it was not set. Context: Optimization Parameters
INFO: Using default value of "false" for parameter "verbose" because it was not set. Context: Optimization Parameters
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_VolAvgTensile_MMA/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_VolAvgTensile_MMA/Analyze_VolAvgTensile_MMA.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_VolAvgTensile_MMA/Analyze_VolAvgTensile_MMA.ref.exo
<end of output>
Test time =   7.20 sec
----------------------------------------------------------
Test Passed.
"Analyze_VolAvgTensile_MMA" end time: Mar 05 06:20 MST
"Analyze_VolAvgTensile_MMA" time elapsed: 00:00:07
----------------------------------------------------------

22/37 Testing: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test: Analyze_Thermomechanics_MMA_IPOPT
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source" "-DTEST_NAME=Analyze_Thermomechanics_MMA_IPOPT" "-DNUM_PROCS=1 1" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DSKIP_EXODIFF=0" "-DSEACAS_EPU=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/epu" "-DSEACAS_EXODIFF=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff" "-DSEACAS_DECOMP=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/decomp" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_Thermomechanics_MMA_IPOPT" "-DIO_COMM_INDEX=0" "-DOUTPUT_MESH=platomain.exo" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgentest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Thermomechanics_MMA_IPOPT
"Analyze_Thermomechanics_MMA_IPOPT" start time: Mar 05 06:20 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_Thermomechanics_MMA_IPOPT/mpirun.source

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
/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-luqwex4i4d3vkq356ubdt7eiqtpb3fw7/bin/exodiff;-i;-m;-f;/projects/NT_Morph/morphormtests/enginetests/Analyze_Thermomechanics_MMA_IPOPT/Analyze_Thermomechanics_MMA_IPOPT.exodiff_commands;platomain.exo;/projects/NT_Morph/morphormtests/enginetests/Analyze_Thermomechanics_MMA_IPOPT/Analyze_Thermomechanics_MMA_IPOPT.ref.exo
<end of output>
Test time =  41.79 sec
----------------------------------------------------------
Test Passed.
"Analyze_Thermomechanics_MMA_IPOPT" end time: Mar 05 06:21 MST
"Analyze_Thermomechanics_MMA_IPOPT" time elapsed: 00:00:41
----------------------------------------------------------

23/37 Testing: Analyze_ParallelESP_MMA
23/37 Test: Analyze_ParallelESP_MMA
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-l6jytvhc5hbma5nsuf5wgd525ay2lngz/bin/cmake" "-DTEST_COMMAND=source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_ParallelESP_MMA/mpirun.source" "-DXMLGEN_COMMAND=/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i" "-DDATA_DIR=/projects/NT_Morph/morphormtests/enginetests/Analyze_ParallelESP_MMA" "-DOUT_FILE=rocker_opt.csm" "-DGOLD_FILE=solution.csm.gold" "-DNUMDIFF_COMMAND=NUMDIFF_COMMAND-NOTFOUND" "-DNUMDIFF_ABSOLUTE=FALSE" "-DNUMDIFF_TOLERANCE=1e-8" "-P" "/projects/NT_Morph/morphormtests/base/config/runxmlgennumdifftest.cmake"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_ParallelESP_MMA
"Analyze_ParallelESP_MMA" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------
Running the command:
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/base/src/input_generator/XMLGenerator plato_input_deck.i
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
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_ParallelESP_MMA/mpirun.source
source /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/enginetests/Analyze_ParallelESP_MMA/mpirun.source
Traceback (most recent call last):
  File "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-maqoe35ijnrftc2kyzzpbnptvx7kc2by/etc/esp/mesh.py", line 1, in <module>
    import ESPtools
  File "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-maqoe35ijnrftc2kyzzpbnptvx7kc2by/etc/esp/ESPtools.py", line 5, in <module>
    from pyCAPS import capsProblem
ModuleNotFoundError: No module named 'pyCAPS'
 Plato CLI: Generating exodus mesh from csm model
*******************************
ESP operation failed.. aborting
*******************************
CMake Error at /projects/NT_Morph/morphormtests/base/config/runxmlgennumdifftest.cmake:16 (message):
  run failed


<end of output>
Test time =   1.92 sec
----------------------------------------------------------
Test Failed.
"Analyze_ParallelESP_MMA" end time: Mar 05 06:21 MST
"Analyze_ParallelESP_MMA" time elapsed: 00:00:01
----------------------------------------------------------

24/37 Testing: runPlatoMathHelpersUnitTests
24/37 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runPlatoMathHelpersUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.49e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest ... [Passed] (0.00938 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect_UnitTest ... [Passed] (0.000265 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_Rect2_UnitTest ... [Passed] (0.000494 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_is_same_UnitTest ... [Passed] (0.00024 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect_UnitTest ... [Passed] (0.00141 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_1_UnitTest ... [Passed] (0.00108 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_SortColumnEntries_UnitTest ... [Passed] (0.00571 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_ToFromFull_UnitTest ... [Passed] (0.0233 sec)
8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... 
 pth::is_same(tMatrixAB->rowMap(), tSlowDumbMatrixAB->rowMap()) = 1 == true : passed
 pth::is_equivalent(tMatrixAB->rowMap(), tMatrixAB->columnIndices(), tMatrixAB->entries(), tSlowDumbMatrixAB->columnIndices(), tSlowDumbMatrixAB->entries()) = 0 == true : FAILED ==> /projects/NT_Morph/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:428
 [FAILED]  (0.02 sec) PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest
 Location: /projects/NT_Morph/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:412
 
9. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusEqualsMatrix_UnitTest ... [Passed] (0.00548 sec)
10. PlatoAnalyzeUnitTests_PlatoMathHelpers_GetDataAsNonBlock_UnitTest ... [Passed] (0.000173 sec)
11. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSum_UnitTest ... [Passed] (0.000107 sec)
12. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_1_UnitTest ... [Passed] (0.000116 sec)
13. PlatoAnalyzeUnitTests_PlatoMathHelpers_InverseMultiply_2_UnitTest ... [Passed] (0.000112 sec)
14. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbRowSummedInverseMultiply_UnitTest ... [Passed] (0.000263 sec)
15. PlatoAnalyzeUnitTests_PlatoMathHelpers_RowSummedInverseMultiply_UnitTest ... [Passed] (0.000183 sec)
16. PlatoAnalyzeUnitTests_PlatoMathHelpers_CondenseMatrix_1_UnitTest ... [Passed] (0.00219 sec)
17. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_1_UnitTest ... [Passed] (0.000369 sec)
18. PlatoAnalyzeUnitTests_PlatoMathHelpers_SlowDumbMatrixMinusMatrix_2_UnitTest ... [Passed] (0.000363 sec)
19. PlatoAnalyzeUnitTests_PlatoMathHelpers_VectorTimesMatrixPlusVector_UnitTest ... [Passed] (0.000159 sec)
20. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMinusMatrix_1_UnitTest ... [Passed] (0.000614 sec)
21. PlatoAnalyzeUnitTests_PlatoMathHelpers_InvertLocalMatrices_UnitTest ... [Passed] (0.000103 sec)
22. PlatoAnalyzeUnitTests_PlatoMathHelpers_ConditionalExpression_UnitTest ... [Passed] (4.12e-05 sec)
23. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixTimesVectorPlusVector_UnitTest ... [Passed] (0.00829 sec)
24. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_3_UnitTest ... [Passed] (0.00231 sec)
25. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect2_UnitTest ... [Passed] (0.00314 sec)
26. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest ... 
 pth::is_same(tMatrixB1A1->rowMap(), tSlowDumbMatrixB1A1->rowMap()) = 1 == true : passed
 pth::is_equivalent(tMatrixB1A1->rowMap(), tMatrixB1A1->columnIndices(), tMatrixB1A1->entries(), tSlowDumbMatrixB1A1->columnIndices(), tSlowDumbMatrixB1A1->entries()) = 1 == true : passed
 pth::is_same(tMatrixA1B3->rowMap(), tSlowDumbMatrixA1B3->rowMap()) = 0 == true : FAILED ==> /projects/NT_Morph/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1614
 pth::is_equivalent(tMatrixA1B3->rowMap(), tMatrixA1B3->columnIndices(), tMatrixA1B3->entries(), tSlowDumbMatrixA1B3->columnIndices(), tSlowDumbMatrixA1B3->entries()) = 0 == true : FAILED ==> /projects/NT_Morph/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1615
 pth::is_same(tMatrixA2B3->rowMap(), tSlowDumbMatrixA2B3->rowMap()) = 0 == true : FAILED ==> /projects/NT_Morph/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1619
 pth::is_equivalent(tMatrixA2B3->rowMap(), tMatrixA2B3->columnIndices(), tMatrixA2B3->entries(), tSlowDumbMatrixA2B3->columnIndices(), tSlowDumbMatrixA2B3->entries()) = 1 == true : passed
 [FAILED]  (0.0013 sec) PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest
 Location: /projects/NT_Morph/morphormtests/analyzetests/PlatoMathHelpersTest.cpp:1415
 
27. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeBlockMatrix_UnitTest ... [Passed] (0.00071 sec)
28. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeNonBlockMatrix_UnitTest ... [Passed] (0.000367 sec)
29. PlatoAnalyzeUnitTests_PlatoMathHelpers_diagonalAveAbs_UnitTest ... [Passed] (0.000258 sec)
30. PlatoAnalyzeUnitTests_PlatoMathHelpers_shiftDiagonal_UnitTest ... [Passed] (0.0208 sec)
31. PlatoAnalyzeUnitTests_PlatoMathHelpers_TransposeSymmetricMatrix_UnitTest ... [Passed] (0.00647 sec)

The following tests FAILED:
    8. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_2_UnitTest ... 
    26. PlatoAnalyzeUnitTests_PlatoMathHelpers_MatrixMatrixMultiply_Rect3_UnitTest ... 

Total Time: 0.116 sec

Summary: total = 32, run = 32, passed = 30, failed = 2

End Result: TEST FAILED
<end of output>
Test time =   1.30 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Mar 05 06:21 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

25/37 Testing: runBLASUnitTests
25/37 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/BLASUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runBLASUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.76e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000218 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.31e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.648 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (6.92e-05 sec)
4. PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest ... [Passed] (0.00439 sec)
5. PlatoAnalyzeUnitTests_PlatoMathHelpers_copy_UnitTest ... [Passed] (0.016 sec)
6. PlatoAnalyzeUnitTests_PlatoMathHelpers_scale_UnitTest ... [Passed] (0.00643 sec)
7. PlatoAnalyzeUnitTests_PlatoMathHelpers_update_UnitTest ... [Passed] (0.00502 sec)

Total Time: 0.68 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.88 sec
----------------------------------------------------------
Test Passed.
"runBLASUnitTests" end time: Mar 05 06:21 MST
"runBLASUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

26/37 Testing: runElectroThermalUnitTests
26/37 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runElectroThermalUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest ... [Passed] (0.0232 sec)
1. PlatoAnalyzeUnitTests_VolumetricForceJouleHeating_UnitTest ... [Passed] (0.00776 sec)
2. PlatoAnalyzeUnitTests_ProblemEvaluatorElectricalThermal_UnitTest ... TachoSolver: Release
====================
TachoSolver: Release
====================
[Passed] (0.0147 sec)

Total Time: 0.0458 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.22 sec
----------------------------------------------------------
Test Passed.
"runElectroThermalUnitTests" end time: Mar 05 06:21 MST
"runElectroThermalUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

27/37 Testing: runEllipticNitscheUnitTests
27/37 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runEllipticNitscheUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.98e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000256 sec)
1. EllipticNitscheTests_StrainTensor_UnitTest ... [Passed] (0.0045 sec)
2. EllipticNitscheTests_StressTensor_UnitTest ... [Passed] (0.011 sec)
3. EllipticNitscheTests_ComputeSideCellVolumes_UnitTest ... [Passed] (0.00533 sec)
4. EllipticNitscheTests_ComputeSideCellFaceAreas_UnitTest ... [Passed] (0.00484 sec)
5. EllipticNitscheTests_ComputeCharacteristicLength_UnitTest ... [Passed] (0.00415 sec)
6. EllipticNitscheTests_NitscheTrialElasticStressEvaluator_UnitTest ... [Passed] (0.00359 sec)
7. EllipticNitscheTests_NitscheTestElasticStressEvaluator_UnitTest ... [Passed] (0.00361 sec)
8. EllipticNitscheTests_NitscheDispMisfitEvaluator_UnitTest ... [Passed] (0.00312 sec)
9. EllipticNitscheTests_LinearMechanicalNitscheBC_UnitTest ... [Passed] (0.00278 sec)
10. EllipticNitscheTests_NitscheTrialHeatFluxEvaluator_UnitTest ... [Passed] (0.00252 sec)
11. EllipticNitscheTests_NitscheTestHeatFluxEvaluator_UnitTest ... [Passed] (0.00255 sec)
12. EllipticNitscheTests_NitscheDispMisfitEvaluator2_UnitTest ... [Passed] (0.00259 sec)
13. EllipticNitscheTests_NitscheTempMisfitEvaluator_UnitTest ... [Passed] (0.00254 sec)
14. EllipticNitscheTests_LinearThermalNitscheBC_UnitTest ... [Passed] (0.00259 sec)
15. EllipticNitscheTests_NitscheTrialHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00252 sec)
16. EllipticNitscheTests_NitscheTestHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00248 sec)
17. EllipticNitscheTests_NitscheTrialThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.0026 sec)
18. EllipticNitscheTests_NitscheTestThermalHyperElasticStressEvaluator_UnitTest ... [Passed] (0.00259 sec)
19. EllipticNitscheTests_NitscheNonLinearMechanics_UnitTest ... [Passed] (0.0027 sec)
20. EllipticNitscheTests_NitscheNonlinearThermoMechanics_UnitTest ... [Passed] (0.00281 sec)
21. EllipticNitscheTests_FactoryNitscheEvaluator_NonlinearThermoMechanics_UnitTest ... [Passed] (0.00284 sec)

Total Time: 0.0749 sec

Summary: total = 22, run = 22, passed = 22, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.21 sec
----------------------------------------------------------
Test Passed.
"runEllipticNitscheUnitTests" end time: Mar 05 06:21 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

28/37 Testing: runLinearMaterialModelUnitTests
28/37 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runLinearMaterialModelUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00017 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000107 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.84e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.85e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.33e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.23e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.18e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.73e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.25e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.15e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.36e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000107 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.01e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.54e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.7e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.69e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.38e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.36e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.28e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.28e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.25e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.24e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.23e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.28e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.25e-05 sec)

Total Time: 0.00149 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Mar 05 06:21 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

29/37 Testing: runPlatoMaterialModelUnitTests
29/37 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runPlatoMaterialModelUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000362 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.95e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000247 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000987 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000158 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000971 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000117 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.00043 sec)

Total Time: 0.00352 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Mar 05 06:21 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/37 Testing: runMaterialBasisUnitTests
30/37 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runMaterialBasisUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.91e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.00024 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.36e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000147 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000112 sec)

Total Time: 0.000641 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Mar 05 06:21 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

31/37 Testing: runReadDataUnitTests
31/37 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/ReadDataUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runReadDataUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.54e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.79e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.31e-05 sec)
3. PlatoAnalyzeUnitTests_readCSV_UnitTest ... [Passed] (0.00705 sec)
4. PlatoAnalyzeUnitTests_uniformSpatialBasis_UnitTest ... [Passed] (0.00878 sec)

Total Time: 0.016 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.17 sec
----------------------------------------------------------
Test Passed.
"runReadDataUnitTests" end time: Mar 05 06:21 MST
"runReadDataUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

32/37 Testing: runPlatoSpatialModelUnitTests
32/37 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runPlatoSpatialModelUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.08e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMask_UnitTest ... [Passed] (0.00658 sec)
1. PlatoAnalyzeUnitTests_PlatoModel_UnitTest ... [Passed] (0.0135 sec)
2. PlatoAnalyzeUnitTests_DefaultBlockNotMarkedAsFixed_UnitTest ... [Passed] (0.00768 sec)
3. PlatoAnalyzeUnitTests_FixedBlockIsMarked_UnitTest ... [Passed] (0.00592 sec)
4. PlatoAnalyzeUnitTests_DefaultBlockWorksetControlUnchanged_UnitTest ... [Passed] (0.00604 sec)
5. PlatoAnalyzeUnitTests_FixedBlockWorksetControlGivesOnes_UnitTest ... [Passed] (0.00488 sec)

Total Time: 0.0448 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoSpatialModelUnitTests" end time: Mar 05 06:21 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

33/37 Testing: runElementUnitTests
33/37 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/ElementUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runElementUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.04e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (6.85e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.98e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (9.5e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (6.09e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.1e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.03e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.93e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.01e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.54e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.21e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (2.98e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.9e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.64e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000199 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000175 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.62e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.63e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.44e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.53e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.1e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.51e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (7.34e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.37e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.21e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (4.01e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.43e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.65e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.93e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.9e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.9e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.33e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.16e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.51e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.15e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.11e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.34e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.17e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.71e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.38e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.11e-05 sec)
42. Tet10_IntegrateExpression_UnitTest ... [Passed] (0.00737 sec)
43. Tet10_JacobianParentCoords_UnitTest ... [Passed] (8.91e-05 sec)
44. Tet10_SurfaceArea_UnitTest ... [Passed] (9.23e-05 sec)
45. Tet4_Tet4_Constants_UnitTest ... [Passed] (3.04e-06 sec)
46. Tet4_Tet4_FaceCubPoints_UnitTest ... [Passed] (4.02e-05 sec)
47. Tet4_Tet4_FaceCubWeights_UnitTest ... [Passed] (3.58e-05 sec)
48. Tet4_MechanicsTet4_CubWeightsSum_UnitTest ... [Passed] (2.75e-06 sec)
49. Tri3_Tri3_Constants_UnitTest ... [Passed] (2.35e-06 sec)
50. Tri3_Tri3_FaceCubPoints_UnitTest ... [Passed] (3.83e-05 sec)
51. Tri3_Tri3_FaceCubWeights_UnitTest ... [Passed] (3.61e-05 sec)
52. Tri3_MechanicsTri3_Constants_UnitTest ... [Passed] (2.16e-06 sec)
53. Tri3_BasisFunctions_UnitTest ... [Passed] (3.67e-05 sec)
54. Tri3_BasisFunctionGradients_UnitTest ... [Passed] (4.62e-05 sec)
55. Tri6_Tri6_Constants_UnitTest ... [Passed] (2.17e-06 sec)
56. Tri6_Tri6_FaceCubPoints_UnitTest ... [Passed] (3.91e-05 sec)
57. Tri6_Tri6_FaceCubWeights_UnitTest ... [Passed] (3.54e-05 sec)
58. Tri6_MechanicsTri6_Constants_UnitTest ... [Passed] (2.16e-06 sec)
59. Tri6_BasisFunctions_UnitTest ... [Passed] (0.000103 sec)
60. Tri6_BasisFunctionGradients_UnitTest ... [Passed] (5.68e-05 sec)
61. Tri6_JacobianParentCoords_UnitTest ... [Passed] (5.98e-05 sec)

Total Time: 0.0102 sec

Summary: total = 62, run = 62, passed = 62, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.15 sec
----------------------------------------------------------
Test Passed.
"runElementUnitTests" end time: Mar 05 06:21 MST
"runElementUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

34/37 Testing: runPlatoMathTypesUnitTests
34/37 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runPlatoMathTypesUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000252 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.84e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.88e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5.21e-06 sec)

Total Time: 0.000421 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Mar 05 06:21 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

35/37 Testing: runTensorNormUnitTests
35/37 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/TensorNormUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runTensorNormUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000343 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.00017 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000154 sec)

Total Time: 0.000769 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Mar 05 06:21 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

36/37 Testing: runCrsMatrixUtilsUnitTests
36/37 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-eirltzngfjhvydq6s3ool2ua2hhcv7cm/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests
"runCrsMatrixUtilsUnitTests" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (4.57e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.56e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.47e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.44e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.82e-05 sec)

Total Time: 0.000273 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Mar 05 06:21 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

37/37 Testing: BamG_UnitTester
37/37 Test: BamG_UnitTester
Command: "/projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/morphormtests/spack-build-kdhnz7w/analyzetests/BamG/unittest
"BamG_UnitTester" start time: Mar 05 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.5e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (5e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (6e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (9e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000107 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.1e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.9e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000577 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Mar 05 06:21 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Mar 05 06:21 MST

large = 1595.99 sec*proc

medium = 302.33 sec*proc

small =  21.22 sec*proc

