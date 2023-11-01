Start testing: Nov 01 05:52 MDT
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.99e-06)

Running unit tests ...

[strallc:740574] *** Process received signal ***
[strallc:740574] Signal: Floating point exception (8)
[strallc:740574] Signal code: Invalid floating point operation (7)
[strallc:740574] Failing at address: 0x7f07eed48120
[strallc:740574] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f07f4042520]
[strallc:740574] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f07eed48120]
[strallc:740574] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f07eecc8c1a]
[strallc:740574] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f07eed683e3]
[strallc:740574] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f07eea64a13]
[strallc:740574] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f07eeb20ce5]
[strallc:740574] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f07ef0f02c3]
[strallc:740574] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f07ef0f97f9]
[strallc:740574] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f07ef09a628]
[strallc:740574] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f07ef09dc2d]
[strallc:740574] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f07ef09dea9]
[strallc:740574] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f07f4796d23]
[strallc:740574] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f07f514048f]
[strallc:740574] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f07f514fd75]
[strallc:740574] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f07fda7ada5]
[strallc:740574] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f07fda7b285]
[strallc:740574] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55a8155c8796]
[strallc:740574] [17] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55a8155ca1ad]
[strallc:740574] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f07fd9201cb]
[strallc:740574] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f07fd926183]
[strallc:740574] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f07fd928093]
[strallc:740574] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f07fd928c57]
[strallc:740574] [22] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55a8155a0b7f]
[strallc:740574] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f07f4029d90]
[strallc:740574] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f07f4029e40]
[strallc:740574] [25] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55a8155a0c75]
[strallc:740574] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.19 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Nov 01 05:52 MDT
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runBLASUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.59e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000109 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (4.28e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.77e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (9.95e-06 sec)
[strallc:740581] *** Process received signal ***
[strallc:740581] Signal: Floating point exception (8)
[strallc:740581] Signal code: Invalid floating point operation (7)
[strallc:740581] Failing at address: 0x7f6008348120
[strallc:740581] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6016c42520]
[strallc:740581] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6008348120]
[strallc:740581] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f60082c8c1a]
[strallc:740581] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f60083683e3]
[strallc:740581] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6008064a13]
[strallc:740581] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6008120ce5]
[strallc:740581] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f60086f02c3]
[strallc:740581] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f60086f97f9]
[strallc:740581] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f600869a628]
[strallc:740581] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f600869dc2d]
[strallc:740581] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f600869dea9]
[strallc:740581] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6016e70d23]
[strallc:740581] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6017e2c48f]
[strallc:740581] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6017e3bd75]
[strallc:740581] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6017f0ada5]
[strallc:740581] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6017f0b285]
[strallc:740581] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55c1b87f3ca8]
[strallc:740581] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6017ed91cb]
[strallc:740581] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6017edf183]
[strallc:740581] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6017ee1093]
[strallc:740581] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6017ee1c57]
[strallc:740581] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BLASUnitTests(main+0x4f)[0x55c1b87f19af]
[strallc:740581] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6016c29d90]
[strallc:740581] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6016c29e40]
[strallc:740581] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BLASUnitTests(_start+0x25)[0x55c1b87f1aa5]
[strallc:740581] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.21 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 01 05:52 MDT
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElectroThermalUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

[strallc:740588] *** Process received signal ***
[strallc:740588] Signal: Floating point exception (8)
[strallc:740588] Signal code: Invalid floating point operation (7)
[strallc:740588] Failing at address: 0x7f4c8e748120
[strallc:740588] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4c93a42520]
[strallc:740588] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4c8e748120]
[strallc:740588] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4c8e6c8c1a]
[strallc:740588] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4c8e7683e3]
[strallc:740588] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4c8e464a13]
[strallc:740588] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4c8e520ce5]
[strallc:740588] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4c8eaf02c3]
[strallc:740588] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4c8eaf97f9]
[strallc:740588] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4c8ea9a628]
[strallc:740588] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4c8ea9dc2d]
[strallc:740588] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4c8ea9dea9]
[strallc:740588] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4c940afd23]
[strallc:740588] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4c94b7848f]
[strallc:740588] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4c94b87d75]
[strallc:740588] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4c9d425da5]
[strallc:740588] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4c9d426285]
[strallc:740588] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55a33a9a2712]
[strallc:740588] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4c94be01cb]
[strallc:740588] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4c94be6183]
[strallc:740588] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4c94be8093]
[strallc:740588] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4c94be8c57]
[strallc:740588] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55a33a9a044f]
[strallc:740588] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4c93a29d90]
[strallc:740588] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4c93a29e40]
[strallc:740588] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55a33a9a0545]
[strallc:740588] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Nov 01 05:52 MDT
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.54e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000378 sec)
[strallc:740595] *** Process received signal ***
[strallc:740595] Signal: Floating point exception (8)
[strallc:740595] Signal code: Invalid floating point operation (7)
[strallc:740595] Failing at address: 0x7f7d66b48120
[strallc:740595] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7d6be42520]
[strallc:740595] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7d66b48120]
[strallc:740595] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7d66ac8c1a]
[strallc:740595] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7d66b683e3]
[strallc:740595] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7d66864a13]
[strallc:740595] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7d66920ce5]
[strallc:740595] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7d66ef02c3]
[strallc:740595] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7d66ef97f9]
[strallc:740595] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7d66e9a628]
[strallc:740595] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7d66e9dc2d]
[strallc:740595] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7d66e9dea9]
[strallc:740595] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7d6c4afd23]
[strallc:740595] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7d6cf3948f]
[strallc:740595] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7d6cf48d75]
[strallc:740595] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7d757e0da5]
[strallc:740595] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7d757e1285]
[strallc:740595] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5646e7167d6e]
[strallc:740595] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7d6cfe01cb]
[strallc:740595] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7d6cfe6183]
[strallc:740595] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7d6cfe8093]
[strallc:740595] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7d6cfe8c57]
[strallc:740595] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5646e71638df]
[strallc:740595] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7d6be29d90]
[strallc:740595] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7d6be29e40]
[strallc:740595] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5646e71639d5]
[strallc:740595] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Nov 01 05:52 MDT
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.34e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000179 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.3e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.06e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.29e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.02e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (6.33e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.21e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.09e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.58e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.81e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000193 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.46e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.92e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.59e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.36e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.87e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.32e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.2e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.02e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.03e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)

Total Time: 0.00243 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 01 05:52 MDT
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000228 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.05e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000196 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00156 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00157 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000148 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000379 sec)

Total Time: 0.00444 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 01 05:52 MDT
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runMaterialBasisUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000364 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000118 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000108 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.000822 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 01 05:52 MDT
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runReadDataUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.37e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.9e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.14e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.24e-05 sec)
[strallc:740623] *** Process received signal ***
[strallc:740623] Signal: Floating point exception (8)
[strallc:740623] Signal code: Invalid floating point operation (7)
[strallc:740623] Failing at address: 0x7f1bedb48120
[strallc:740623] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1bf2e42520]
[strallc:740623] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1bedb48120]
[strallc:740623] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1bedac8c1a]
[strallc:740623] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1bedb683e3]
[strallc:740623] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1bed864a13]
[strallc:740623] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1bed920ce5]
[strallc:740623] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1bedef02c3]
[strallc:740623] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1bedef97f9]
[strallc:740623] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1bede9a628]
[strallc:740623] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1bede9dc2d]
[strallc:740623] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1bede9dea9]
[strallc:740623] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1bf3596d23]
[strallc:740623] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1bf3f1c48f]
[strallc:740623] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1bf3f2bd75]
[strallc:740623] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1bfc72fda5]
[strallc:740623] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1bfc730285]
[strallc:740623] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56375204e927]
[strallc:740623] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1bfc6fc1cb]
[strallc:740623] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1bfc702183]
[strallc:740623] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1bfc704093]
[strallc:740623] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1bfc704c57]
[strallc:740623] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ReadDataUnitTests(main+0x4f)[0x56375204a57f]
[strallc:740623] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1bf2e29d90]
[strallc:740623] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1bf2e29e40]
[strallc:740623] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ReadDataUnitTests(_start+0x25)[0x56375204a675]
[strallc:740623] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.19 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Nov 01 05:52 MDT
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.87e-06)

Running unit tests ...

[strallc:740630] *** Process received signal ***
[strallc:740630] Signal: Floating point exception (8)
[strallc:740630] Signal code: Invalid floating point operation (7)
[strallc:740630] Failing at address: 0x7f5f80948120
[strallc:740630] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5f85c42520]
[strallc:740630] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5f80948120]
[strallc:740630] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5f808c8c1a]
[strallc:740630] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5f809683e3]
[strallc:740630] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5f80664a13]
[strallc:740630] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5f80720ce5]
[strallc:740630] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5f80cf02c3]
[strallc:740630] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5f80cf97f9]
[strallc:740630] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5f80c9a628]
[strallc:740630] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5f80c9dc2d]
[strallc:740630] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5f80c9dea9]
[strallc:740630] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5f86d27d23]
[strallc:740630] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5f86da948f]
[strallc:740630] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5f86db8d75]
[strallc:740630] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5f8f6edda5]
[strallc:740630] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5f8f6ee285]
[strallc:740630] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x5621dba16b82]
[strallc:740630] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5f86eb91cb]
[strallc:740630] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5f86ebf183]
[strallc:740630] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5f86ec1093]
[strallc:740630] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5f86ec1c57]
[strallc:740630] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x5621dba143df]
[strallc:740630] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5f85c29d90]
[strallc:740630] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5f85c29e40]
[strallc:740630] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x5621dba144d5]
[strallc:740630] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Nov 01 05:52 MDT
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElementUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.45e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.15e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.24e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.16e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (2.77e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.77e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.5e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.57e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (7.79e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.78e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (1.87e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (2.93e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (4.02e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.92e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000152 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000159 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.17e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.92e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.69e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.6e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.46e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000116 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (4.81e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.21e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.06e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (5.88e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (2.71e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (4.98e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.43e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.79e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (7.69e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (2.74e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.22e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.78e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (3.47e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.02e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (8.54e-06 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (2.23e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (1.95e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.64e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (1.9e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (4.95e-05 sec)
[strallc:740637] *** Process received signal ***
[strallc:740637] Signal: Floating point exception (8)
[strallc:740637] Signal code: Invalid floating point operation (7)
[strallc:740637] Failing at address: 0x7fa4e6948120
[strallc:740637] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa4f4c42520]
[strallc:740637] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa4e6948120]
[strallc:740637] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa4e68c8c1a]
[strallc:740637] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa4e69683e3]
[strallc:740637] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa4e6664a13]
[strallc:740637] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa4e6720ce5]
[strallc:740637] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa4e6cb52c3]
[strallc:740637] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa4e6cbe7f9]
[strallc:740637] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa4e6c5f628]
[strallc:740637] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa4e6c62c2d]
[strallc:740637] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa4e6c62ea9]
[strallc:740637] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa4f5270d23]
[strallc:740637] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa4f57c848f]
[strallc:740637] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa4f57d7d75]
[strallc:740637] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa4f5b5cda5]
[strallc:740637] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa4f5b5d285]
[strallc:740637] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563f7640f9a8]
[strallc:740637] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa4f5a041cb]
[strallc:740637] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa4f5a0a183]
[strallc:740637] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa4f5a0c093]
[strallc:740637] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa4f5a0cc57]
[strallc:740637] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElementUnitTests(main+0x4f)[0x563f763e5e9f]
[strallc:740637] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa4f4c29d90]
[strallc:740637] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa4f4c29e40]
[strallc:740637] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElementUnitTests(_start+0x25)[0x563f763e5f95]
[strallc:740637] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.19 sec
----------------------------------------------------------
Test Failed.
"runElementUnitTests" end time: Nov 01 05:52 MDT
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000215 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.97e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (2e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5e-06 sec)

Total Time: 0.000364 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 01 05:52 MDT
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runTensorNormUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.22e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000373 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000136 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000107 sec)

Total Time: 0.00076 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 01 05:52 MDT
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.8e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.81e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.86e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.53e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.1e-05 sec)

Total Time: 0.000145 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 01 05:52 MDT
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runThermostaticUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.9e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000216 sec)
[strallc:740665] *** Process received signal ***
[strallc:740665] Signal: Floating point exception (8)
[strallc:740665] Signal code: Invalid floating point operation (7)
[strallc:740665] Failing at address: 0x7fac16348120
[strallc:740665] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fac1b642520]
[strallc:740665] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fac16348120]
[strallc:740665] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fac162c8c1a]
[strallc:740665] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fac163683e3]
[strallc:740665] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fac16064a13]
[strallc:740665] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fac16120ce5]
[strallc:740665] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fac166f02c3]
[strallc:740665] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fac166f97f9]
[strallc:740665] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fac1669a628]
[strallc:740665] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fac1669dc2d]
[strallc:740665] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fac1669dea9]
[strallc:740665] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fac1bd96d23]
[strallc:740665] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fac1c74048f]
[strallc:740665] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fac1c74fd75]
[strallc:740665] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fac25089da5]
[strallc:740665] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fac2508a285]
[strallc:740665] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5627d45b0c78]
[strallc:740665] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fac24f2f1cb]
[strallc:740665] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fac24f35183]
[strallc:740665] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fac24f37093]
[strallc:740665] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fac24f37c57]
[strallc:740665] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5627d45a01ef]
[strallc:740665] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fac1b629d90]
[strallc:740665] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fac1b629e40]
[strallc:740665] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5627d45a02e5]
[strallc:740665] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Nov 01 05:52 MDT
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElastostaticUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.17e-06)

Running unit tests ...

[strallc:740672] *** Process received signal ***
[strallc:740672] Signal: Floating point exception (8)
[strallc:740672] Signal code: Invalid floating point operation (7)
[strallc:740672] Failing at address: 0x7f41ec548120
[strallc:740672] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f41f1842520]
[strallc:740672] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f41ec548120]
[strallc:740672] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f41ec4c8c1a]
[strallc:740672] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f41ec5683e3]
[strallc:740672] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f41ec264a13]
[strallc:740672] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f41ec320ce5]
[strallc:740672] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f41ec8f02c3]
[strallc:740672] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f41ec8f97f9]
[strallc:740672] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f41ec89a628]
[strallc:740672] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f41ec89dc2d]
[strallc:740672] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f41ec89dea9]
[strallc:740672] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f41f2922d23]
[strallc:740672] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f41f29a948f]
[strallc:740672] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f41f29b8d75]
[strallc:740672] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f41fb2e5da5]
[strallc:740672] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f41fb2e6285]
[strallc:740672] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56131770b323]
[strallc:740672] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f41f2ab91cb]
[strallc:740672] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f41f2abf183]
[strallc:740672] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f41f2ac1093]
[strallc:740672] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f41f2ac1c57]
[strallc:740672] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5613176fb11f]
[strallc:740672] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f41f1829d90]
[strallc:740672] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f41f1829e40]
[strallc:740672] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5613176fb215]
[strallc:740672] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.21 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Nov 01 05:52 MDT
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.31e-06)

Running unit tests ...

[strallc:740679] *** Process received signal ***
[strallc:740679] Signal: Floating point exception (8)
[strallc:740679] Signal code: Invalid floating point operation (7)
[strallc:740679] Failing at address: 0x7f3770748120
[strallc:740679] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3775a42520]
[strallc:740679] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3770748120]
[strallc:740679] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f37706c8c1a]
[strallc:740679] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f37707683e3]
[strallc:740679] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3770464a13]
[strallc:740679] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3770520ce5]
[strallc:740679] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3770af02c3]
[strallc:740679] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3770af97f9]
[strallc:740679] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3770a9a628]
[strallc:740679] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3770a9dc2d]
[strallc:740679] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3770a9dea9]
[strallc:740679] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3776596d23]
[strallc:740679] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f377f4c248f]
[strallc:740679] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f377f4d1d75]
[strallc:740679] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f377f5a2da5]
[strallc:740679] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f377f5a3285]
[strallc:740679] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x560a511e6273]
[strallc:740679] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f377f56f1cb]
[strallc:740679] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f377f575183]
[strallc:740679] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f377f577093]
[strallc:740679] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f377f577c57]
[strallc:740679] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x560a511d195f]
[strallc:740679] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3775a29d90]
[strallc:740679] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3775a29e40]
[strallc:740679] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x560a511d1a55]
[strallc:740679] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runElastic_Tet10UnitTests" end time: Nov 01 05:52 MDT
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runThermoelasticUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

[strallc:740686] *** Process received signal ***
[strallc:740686] Signal: Floating point exception (8)
[strallc:740686] Signal code: Invalid floating point operation (7)
[strallc:740686] Failing at address: 0x7f2f16548120
[strallc:740686] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2f1b842520]
[strallc:740686] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2f16548120]
[strallc:740686] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2f164c8c1a]
[strallc:740686] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2f165683e3]
[strallc:740686] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2f16264a13]
[strallc:740686] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2f16320ce5]
[strallc:740686] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2f168f02c3]
[strallc:740686] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2f168f97f9]
[strallc:740686] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2f1689a628]
[strallc:740686] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2f1689dc2d]
[strallc:740686] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2f1689dea9]
[strallc:740686] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2f1bf96d23]
[strallc:740686] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2f1c98348f]
[strallc:740686] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2f1c992d75]
[strallc:740686] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f2f252b9540]
[strallc:740686] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55c4137b8c89]
[strallc:740686] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2f1cab91cb]
[strallc:740686] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2f1cabf183]
[strallc:740686] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2f1cac1093]
[strallc:740686] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2f1cac1c57]
[strallc:740686] [20] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55c4137b590f]
[strallc:740686] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2f1b829d90]
[strallc:740686] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2f1b829e40]
[strallc:740686] [23] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55c4137b5a05]
[strallc:740686] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Nov 01 05:52 MDT
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runAugLagStressUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.44e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (5.96e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.74e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.7e-05 sec)
[strallc:740693] *** Process received signal ***
[strallc:740693] Signal: Floating point exception (8)
[strallc:740693] Signal code: Invalid floating point operation (7)
[strallc:740693] Failing at address: 0x7f9439b48120
[strallc:740693] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f943ee42520]
[strallc:740693] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9439b48120]
[strallc:740693] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9439ac8c1a]
[strallc:740693] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9439b683e3]
[strallc:740693] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9439864a13]
[strallc:740693] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9439920ce5]
[strallc:740693] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9439ef02c3]
[strallc:740693] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9439ef97f9]
[strallc:740693] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9439e9a628]
[strallc:740693] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9439e9dc2d]
[strallc:740693] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9439e9dea9]
[strallc:740693] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f943f596d23]
[strallc:740693] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f944063148f]
[strallc:740693] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9440640d75]
[strallc:740693] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9448ed6da5]
[strallc:740693] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9448ed7285]
[strallc:740693] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ccbb7f3138]
[strallc:740693] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f94406b91cb]
[strallc:740693] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f94406bf183]
[strallc:740693] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f94406c1093]
[strallc:740693] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f94406c1c57]
[strallc:740693] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55ccbb7e979f]
[strallc:740693] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f943ee29d90]
[strallc:740693] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f943ee29e40]
[strallc:740693] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55ccbb7e9895]
[strallc:740693] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Nov 01 05:52 MDT
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElectrostaticsUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

[strallc:740700] *** Process received signal ***
[strallc:740700] Signal: Floating point exception (8)
[strallc:740700] Signal code: Invalid floating point operation (7)
[strallc:740700] Failing at address: 0x7f0164748120
[strallc:740700] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0169a42520]
[strallc:740700] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0164748120]
[strallc:740700] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f01646c8c1a]
[strallc:740700] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f01647683e3]
[strallc:740700] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0164464a13]
[strallc:740700] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0164520ce5]
[strallc:740700] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0164af02c3]
[strallc:740700] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0164af97f9]
[strallc:740700] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0164a9a628]
[strallc:740700] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0164a9dc2d]
[strallc:740700] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0164a9dea9]
[strallc:740700] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f016ab27d23]
[strallc:740700] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f016aba948f]
[strallc:740700] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f016abb8d75]
[strallc:740700] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f01734e9da5]
[strallc:740700] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f01734ea285]
[strallc:740700] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55599652e748]
[strallc:740700] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f016acb91cb]
[strallc:740700] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f016acbf183]
[strallc:740700] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f016acc1093]
[strallc:740700] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f016acc1c57]
[strallc:740700] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55599652990f]
[strallc:740700] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0169a29d90]
[strallc:740700] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0169a29e40]
[strallc:740700] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x555996529a05]
[strallc:740700] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.19 sec
----------------------------------------------------------
Test Failed.
"runElectrostaticsUnitTests" end time: Nov 01 05:52 MDT
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElectroelasticUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.23e-06)

Running unit tests ...

[strallc:740707] *** Process received signal ***
[strallc:740707] Signal: Floating point exception (8)
[strallc:740707] Signal code: Invalid floating point operation (7)
[strallc:740707] Failing at address: 0x7f12f7d48120
[strallc:740707] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f12fd042520]
[strallc:740707] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f12f7d48120]
[strallc:740707] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12f7cc8c1a]
[strallc:740707] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12f7d683e3]
[strallc:740707] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f12f7a64a13]
[strallc:740707] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f12f7b20ce5]
[strallc:740707] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12f80f02c3]
[strallc:740707] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12f80f97f9]
[strallc:740707] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f12f809a628]
[strallc:740707] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f12f809dc2d]
[strallc:740707] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f12f809dea9]
[strallc:740707] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f12fd6afd23]
[strallc:740707] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f12fe17848f]
[strallc:740707] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f12fe187d75]
[strallc:740707] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1306a09da5]
[strallc:740707] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1306a0a285]
[strallc:740707] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55b2ac6d2ed3]
[strallc:740707] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f12fe1e01cb]
[strallc:740707] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f12fe1e6183]
[strallc:740707] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f12fe1e8093]
[strallc:740707] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f12fe1e8c57]
[strallc:740707] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55b2ac6d0f5f]
[strallc:740707] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f12fd029d90]
[strallc:740707] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f12fd029e40]
[strallc:740707] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55b2ac6d1055]
[strallc:740707] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runElectroelasticUnitTests" end time: Nov 01 05:52 MDT
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.66e-06)

Running unit tests ...

[strallc:740714] *** Process received signal ***
[strallc:740714] Signal: Floating point exception (8)
[strallc:740714] Signal code: Invalid floating point operation (7)
[strallc:740714] Failing at address: 0x7fbf13148120
[strallc:740714] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbf18442520]
[strallc:740714] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbf13148120]
[strallc:740714] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbf130c8c1a]
[strallc:740714] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbf131683e3]
[strallc:740714] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbf12e64a13]
[strallc:740714] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbf12f20ce5]
[strallc:740714] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbf134f02c3]
[strallc:740714] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbf134f97f9]
[strallc:740714] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbf1349a628]
[strallc:740714] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbf1349dc2d]
[strallc:740714] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbf1349dea9]
[strallc:740714] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbf18aafd23]
[strallc:740714] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbf1953948f]
[strallc:740714] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbf19548d75]
[strallc:740714] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fbf21dd7540]
[strallc:740714] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55566e62b562]
[strallc:740714] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbf195e01cb]
[strallc:740714] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbf195e6183]
[strallc:740714] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbf195e8093]
[strallc:740714] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbf195e8c57]
[strallc:740714] [20] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55566e62984f]
[strallc:740714] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbf18429d90]
[strallc:740714] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbf18429e40]
[strallc:740714] [23] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55566e629945]
[strallc:740714] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Nov 01 05:52 MDT
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.93e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_TachoSolver_NonBlockMatrix_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000010 s

TachoSolver: Release
====================
[Passed] (0.00068 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000218 sec)
2. PlatoAnalyzeUnitTests_TachoSolver_BlockMatrix_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000006 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.000187 sec)
[strallc:740721] *** Process received signal ***
[strallc:740721] Signal: Floating point exception (8)
[strallc:740721] Signal code: Invalid floating point operation (7)
[strallc:740721] Failing at address: 0x7f015e348120
[strallc:740721] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0163242520]
[strallc:740721] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f015e348120]
[strallc:740721] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f015e2c8c1a]
[strallc:740721] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f015e3683e3]
[strallc:740721] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f015e064a13]
[strallc:740721] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f015e120ce5]
[strallc:740721] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f015e6f02c3]
[strallc:740721] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f015e6f97f9]
[strallc:740721] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f015e69a628]
[strallc:740721] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f015e69dc2d]
[strallc:740721] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f015e69dea9]
[strallc:740721] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f01638afd23]
[strallc:740721] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f016437848f]
[strallc:740721] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0164387d75]
[strallc:740721] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f016d86bda5]
[strallc:740721] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f016d86c285]
[strallc:740721] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x56012d0c2b56]
[strallc:740721] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f01643e01cb]
[strallc:740721] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f01643e6183]
[strallc:740721] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f01643e8093]
[strallc:740721] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f01643e8c57]
[strallc:740721] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x56012d0b4fff]
[strallc:740721] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0163229d90]
[strallc:740721] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0163229e40]
[strallc:740721] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x56012d0b50f5]
[strallc:740721] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Nov 01 05:52 MDT
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.99e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000216 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.57e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000113 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.54e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.63e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.32e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.18e-05 sec)
[strallc:740728] *** Process received signal ***
[strallc:740728] Signal: Floating point exception (8)
[strallc:740728] Signal code: Invalid floating point operation (7)
[strallc:740728] Failing at address: 0x7f7816d48120
[strallc:740728] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f781c042520]
[strallc:740728] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7816d48120]
[strallc:740728] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7816cc8c1a]
[strallc:740728] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7816d683e3]
[strallc:740728] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7816a64a13]
[strallc:740728] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7816b20ce5]
[strallc:740728] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f78170f02c3]
[strallc:740728] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f78170f97f9]
[strallc:740728] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f781709a628]
[strallc:740728] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f781709dc2d]
[strallc:740728] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f781709dea9]
[strallc:740728] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f781cb96d23]
[strallc:740728] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f78260c148f]
[strallc:740728] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f78260d0d75]
[strallc:740728] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f78261a1da5]
[strallc:740728] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f78261a2285]
[strallc:740728] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fba38b7ca8]
[strallc:740728] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f782616e1cb]
[strallc:740728] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7826174183]
[strallc:740728] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7826176093]
[strallc:740728] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7826176c57]
[strallc:740728] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55fba38aee1f]
[strallc:740728] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f781c029d90]
[strallc:740728] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f781c029e40]
[strallc:740728] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55fba38aef15]
[strallc:740728] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressCriterionUnitTests" end time: Nov 01 05:52 MDT
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.9e-06)

Running unit tests ...

[strallc:740735] *** Process received signal ***
[strallc:740735] Signal: Floating point exception (8)
[strallc:740735] Signal code: Invalid floating point operation (7)
[strallc:740735] Failing at address: 0x7fd278f48120
[strallc:740735] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd27e242520]
[strallc:740735] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd278f48120]
[strallc:740735] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd278ec8c1a]
[strallc:740735] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd278f683e3]
[strallc:740735] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd278c64a13]
[strallc:740735] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd278d20ce5]
[strallc:740735] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd2792f02c3]
[strallc:740735] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd2792f97f9]
[strallc:740735] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd27929a628]
[strallc:740735] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd27929dc2d]
[strallc:740735] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd27929dea9]
[strallc:740735] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd27e996d23]
[strallc:740735] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd27fa3148f]
[strallc:740735] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd27fa40d75]
[strallc:740735] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd288363da5]
[strallc:740735] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd288364285]
[strallc:740735] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x562da3bd580f]
[strallc:740735] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd27fab91cb]
[strallc:740735] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd27fabf183]
[strallc:740735] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd27fac1093]
[strallc:740735] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd27fac1c57]
[strallc:740735] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x562da3bd1d5f]
[strallc:740735] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd27e229d90]
[strallc:740735] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd27e229e40]
[strallc:740735] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x562da3bd1e55]
[strallc:740735] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Nov 01 05:52 MDT
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.02e-06)

Running unit tests ...

0. VolumeAverageCriterionTests_VolumeAverageVonMisesStressAxial_3D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     24

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000014 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00985 sec)
1. VolumeAverageCriterionTests_VolumeAverageVonMisesStressShear_3D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     24

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000014 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00537 sec)
2. VolumeAverageCriterionTests_VolumeAverageVonMisesStressGradientZ_3D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     72

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000022 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.576628e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.569136e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.400581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.694600e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.237166e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.722538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.495105e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.362815e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 2.050039e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.570089e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.388810e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.187868e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.826046e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.113703e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.769106e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.659939e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.185438e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.564168e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.697381e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.234850e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.653340e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.697644e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.420276e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.823684e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.595816e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.71791486e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     6.51922960e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.03028697e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     5.76712011e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     5.04842390e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     3.40314443e-09
TachoSolver: Release
====================
[Passed] (0.0188 sec)
3. VolumeAverageCriterionTests_VolumeAverageTensileEnergyAxial_3D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     24

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.00399 sec)
4. VolumeAverageCriterionTests_VolumeAverageTensileEnergyShear_3D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     24

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.00394 sec)
5. VolumeAverageCriterionTests_VolumeAverageTensileEnergyGradientZ_3D_UnitTest ... TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                     72

  A is a small problem ( < 1024 ) and LAPACK is used

TachoSolver: Initialize
=======================
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.977042e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.160929e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.265998e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 2.204685e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.209610e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.493225e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.692602e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.727943e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 2.140070e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.759422e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.562929e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.801805e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.627816e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.314602e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.635489e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.159910e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.493813e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.720080e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.005061e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.466948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.492774e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.675023e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.361806e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.085003e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644944e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     8.50874926e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.40643053e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     1.70676806e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     2.73218781e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.48685464e-09
1.00000000e-06     2.24863477e+00     2.24863479e+00     2.09527653e-08
TachoSolver: Release
====================
[Passed] (0.0187 sec)

Total Time: 0.0608 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 01 05:52 MDT
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.44e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.95e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.76e-05 sec)
[strallc:740749] *** Process received signal ***
[strallc:740749] Signal: Floating point exception (8)
[strallc:740749] Signal code: Invalid floating point operation (7)
[strallc:740749] Failing at address: 0x7f8da1548120
[strallc:740749] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8da6842520]
[strallc:740749] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8da1548120]
[strallc:740749] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8da14c8c1a]
[strallc:740749] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8da15683e3]
[strallc:740749] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8da1264a13]
[strallc:740749] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8da1320ce5]
[strallc:740749] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8da18f02c3]
[strallc:740749] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8da18f97f9]
[strallc:740749] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8da189a628]
[strallc:740749] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8da189dc2d]
[strallc:740749] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8da189dea9]
[strallc:740749] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8da7396d23]
[strallc:740749] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8db02c948f]
[strallc:740749] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8db02d8d75]
[strallc:740749] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8db03a9da5]
[strallc:740749] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8db03aa285]
[strallc:740749] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55c0beb5274b]
[strallc:740749] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8db03761cb]
[strallc:740749] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8db037c183]
[strallc:740749] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8db037e093]
[strallc:740749] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8db037ec57]
[strallc:740749] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55c0beb4229f]
[strallc:740749] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8da6829d90]
[strallc:740749] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8da6829e40]
[strallc:740749] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55c0beb42395]
[strallc:740749] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.19 sec
----------------------------------------------------------
Test Failed.
"runElastostaticTotalLagrangianUnitTests" end time: Nov 01 05:52 MDT
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.34e-06)

Running unit tests ...

[strallc:740756] *** Process received signal ***
[strallc:740756] Signal: Floating point exception (8)
[strallc:740756] Signal code: Invalid floating point operation (7)
[strallc:740756] Failing at address: 0x7f8ee2748120
[strallc:740756] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8ee7a42520]
[strallc:740756] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8ee2748120]
[strallc:740756] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8ee26c8c1a]
[strallc:740756] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8ee27683e3]
[strallc:740756] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8ee2464a13]
[strallc:740756] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8ee2520ce5]
[strallc:740756] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8ee2af02c3]
[strallc:740756] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8ee2af97f9]
[strallc:740756] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8ee2a9a628]
[strallc:740756] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8ee2a9dc2d]
[strallc:740756] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8ee2a9dea9]
[strallc:740756] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8ee80afd23]
[strallc:740756] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8ee8b7848f]
[strallc:740756] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8ee8b87d75]
[strallc:740756] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8ef1422da5]
[strallc:740756] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8ef1423285]
[strallc:740756] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x558695387888]
[strallc:740756] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8ee8be01cb]
[strallc:740756] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8ee8be6183]
[strallc:740756] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8ee8be8093]
[strallc:740756] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8ee8be8c57]
[strallc:740756] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x558695369aef]
[strallc:740756] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8ee7a29d90]
[strallc:740756] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8ee7a29e40]
[strallc:740756] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x558695369be5]
[strallc:740756] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.20 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 01 05:52 MDT
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:740763] *** Process received signal ***
[strallc:740763] Signal: Floating point exception (8)
[strallc:740763] Signal code: Invalid floating point operation (7)
[strallc:740763] Failing at address: 0x7effe8748120
[strallc:740763] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7effeda42520]
[strallc:740763] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7effe8748120]
[strallc:740763] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7effe86c8c1a]
[strallc:740763] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7effe87683e3]
[strallc:740763] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7effe8464a13]
[strallc:740763] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7effe8520ce5]
[strallc:740763] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7effe8af02c3]
[strallc:740763] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7effe8af97f9]
[strallc:740763] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7effe8a9a628]
[strallc:740763] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7effe8a9dc2d]
[strallc:740763] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7effe8a9dea9]
[strallc:740763] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7effee196d23]
[strallc:740763] [12] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7effef25148f]
[strallc:740763] [13] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7effef260d75]
[strallc:740763] [14] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efff7af3da5]
[strallc:740763] [15] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efff7af4285]
[strallc:740763] [16] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55a88964b033]
[strallc:740763] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7effef2b91cb]
[strallc:740763] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7effef2bf183]
[strallc:740763] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7effef2c1093]
[strallc:740763] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7effef2c1c57]
[strallc:740763] [21] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55a889642bef]
[strallc:740763] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7effeda29d90]
[strallc:740763] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7effeda29e40]
[strallc:740763] [24] /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55a889642ce5]
[strallc:740763] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.18 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Nov 01 05:52 MDT
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runTachoSolverUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.69e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.2168e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 9.416e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000085 s

ExternalInterface:: factorize time 0.000107899
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000235366
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000003 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000208659
tacho:: relative error = 4.67673e-16
tacho PASS 
TachoSolver: Release
====================
testing double type (non-symmetric matrix)--------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 1.5382e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 4.48e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000077 s

ExternalInterface:: factorize time 9.8729e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000225464
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000011 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000222225
tacho:: relative error = 2.1883e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00138 sec)

Total Time: 0.00148 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 01 05:52 MDT
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests
"runMeshMapUnitTests" start time: Nov 01 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.33e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0151 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00692 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00288 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00121 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00533 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.37e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.99e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00356 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00345 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00333 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00124 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0037 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00357 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 3.33067e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -7.77156e-16) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 [FAILED]  (0.00131 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00368 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.06 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.36 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[13472,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.62 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 01 05:53 MDT
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-pr5fyjf/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 01 05:53 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.3e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (5e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000116 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.7e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000643 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 01 05:53 MDT
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 01 05:53 MDT
