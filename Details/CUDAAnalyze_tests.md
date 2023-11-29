Start testing: Nov 29 06:22 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.15e-06)

Running unit tests ...

[strallc:3442474] *** Process received signal ***
[strallc:3442474] Signal: Floating point exception (8)
[strallc:3442474] Signal code: Invalid floating point operation (7)
[strallc:3442474] Failing at address: 0x7fc31f948120
[strallc:3442474] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc387842520]
[strallc:3442474] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc31f948120]
[strallc:3442474] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc31f8c8c1a]
[strallc:3442474] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc31f9683e3]
[strallc:3442474] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc31f664a13]
[strallc:3442474] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc31f720ce5]
[strallc:3442474] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc3714b52c3]
[strallc:3442474] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc3714be7f9]
[strallc:3442474] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc37145f628]
[strallc:3442474] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc371462c2d]
[strallc:3442474] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc371462ea9]
[strallc:3442474] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc387f96d23]
[strallc:3442474] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc388390b0f]
[strallc:3442474] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc3883a03e5]
[strallc:3442474] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc3a9ff835d]
[strallc:3442474] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc3a9ff8585]
[strallc:3442474] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_86b2f03e_343397718createSquareMatrixEv+0xfa)[0x5627fc13e94a]
[strallc:3442474] [17] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5627fc1401bd]
[strallc:3442474] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc3a9f9b25b]
[strallc:3442474] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc3a9fa1223]
[strallc:3442474] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc3a9fa3133]
[strallc:3442474] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc3a9fa3cf7]
[strallc:3442474] [22] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5627fc10a35f]
[strallc:3442474] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc387829d90]
[strallc:3442474] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc387829e40]
[strallc:3442474] [25] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5627fc10a565]
[strallc:3442474] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.02 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Nov 29 06:22 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runBLASUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000194 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.53e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.665 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.52e-05 sec)
[strallc:3442486] *** Process received signal ***
[strallc:3442486] Signal: Floating point exception (8)
[strallc:3442486] Signal code: Invalid floating point operation (7)
[strallc:3442486] Failing at address: 0x7fcd22948120
[strallc:3442486] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcda2642520]
[strallc:3442486] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcd22948120]
[strallc:3442486] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcd228c8c1a]
[strallc:3442486] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcd229683e3]
[strallc:3442486] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcd22664a13]
[strallc:3442486] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcd22720ce5]
[strallc:3442486] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcd250b52c3]
[strallc:3442486] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcd250be7f9]
[strallc:3442486] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcd2505f628]
[strallc:3442486] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcd25062c2d]
[strallc:3442486] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcd25062ea9]
[strallc:3442486] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcda2c70d23]
[strallc:3442486] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcda3190b0f]
[strallc:3442486] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcda31a03e5]
[strallc:3442486] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcdad6f735d]
[strallc:3442486] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcdad6f7585]
[strallc:3442486] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55fd2f143da8]
[strallc:3442486] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcda79c425b]
[strallc:3442486] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcda79ca223]
[strallc:3442486] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcda79cc133]
[strallc:3442486] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcda79cccf7]
[strallc:3442486] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests(main+0x4f)[0x55fd2f14208f]
[strallc:3442486] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcda2629d90]
[strallc:3442486] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcda2629e40]
[strallc:3442486] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests(_start+0x25)[0x55fd2f142295]
[strallc:3442486] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.79 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 29 06:22 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElectroThermalUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

[strallc:3442498] *** Process received signal ***
[strallc:3442498] Signal: Floating point exception (8)
[strallc:3442498] Signal code: Invalid floating point operation (7)
[strallc:3442498] Failing at address: 0x7f294c948120
[strallc:3442498] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f29b4842520]
[strallc:3442498] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f294c948120]
[strallc:3442498] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f294c8c8c1a]
[strallc:3442498] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f294c9683e3]
[strallc:3442498] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f294c664a13]
[strallc:3442498] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f294c720ce5]
[strallc:3442498] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f299e4b52c3]
[strallc:3442498] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f299e4be7f9]
[strallc:3442498] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f299e45f628]
[strallc:3442498] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f299e462c2d]
[strallc:3442498] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f299e462ea9]
[strallc:3442498] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f29b4ecbd23]
[strallc:3442498] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f29b4f49b0f]
[strallc:3442498] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f29b4f593e5]
[strallc:3442498] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f29d6f9235d]
[strallc:3442498] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f29d6f92585]
[strallc:3442498] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x562da91130a2]
[strallc:3442498] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f29b5bc425b]
[strallc:3442498] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f29b5bca223]
[strallc:3442498] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f29b5bcc133]
[strallc:3442498] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f29b5bcccf7]
[strallc:3442498] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x562da910b2ef]
[strallc:3442498] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f29b4829d90]
[strallc:3442498] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f29b4829e40]
[strallc:3442498] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x562da910b4f5]
[strallc:3442498] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Nov 29 06:22 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000317 sec)
[strallc:3442510] *** Process received signal ***
[strallc:3442510] Signal: Floating point exception (8)
[strallc:3442510] Signal code: Invalid floating point operation (7)
[strallc:3442510] Failing at address: 0x7fcd70f48120
[strallc:3442510] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcdd8e42520]
[strallc:3442510] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcd70f48120]
[strallc:3442510] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcd70ec8c1a]
[strallc:3442510] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcd70f683e3]
[strallc:3442510] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcd70c64a13]
[strallc:3442510] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcd70d20ce5]
[strallc:3442510] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcdc2ab52c3]
[strallc:3442510] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcdc2abe7f9]
[strallc:3442510] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcdc2a5f628]
[strallc:3442510] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcdc2a62c2d]
[strallc:3442510] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcdc2a62ea9]
[strallc:3442510] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcdda4c6d23]
[strallc:3442510] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcdd9990b0f]
[strallc:3442510] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcdd99a03e5]
[strallc:3442510] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcdfb64435d]
[strallc:3442510] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcdfb644585]
[strallc:3442510] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563b70283408]
[strallc:3442510] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcdda5c425b]
[strallc:3442510] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcdda5ca223]
[strallc:3442510] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcdda5cc133]
[strallc:3442510] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcdda5cccf7]
[strallc:3442510] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x563b7027a8ff]
[strallc:3442510] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcdd8e29d90]
[strallc:3442510] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcdd8e29e40]
[strallc:3442510] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x563b7027ab05]
[strallc:3442510] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Nov 29 06:22 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00015 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000109 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.83e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.78e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.19e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.3e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.32e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.23e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.1e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000108 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.04e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.76e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.39e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.38e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.37e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)

Total Time: 0.00148 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 29 06:22 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000352 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.36e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000248 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000953 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000151 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000931 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000112 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000418 sec)

Total Time: 0.00341 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 29 06:22 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runMaterialBasisUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000227 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.49e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000134 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.00013 sec)

Total Time: 0.000631 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 29 06:22 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runReadDataUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.69e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.24e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.5e-05 sec)
[strallc:3442558] *** Process received signal ***
[strallc:3442558] Signal: Floating point exception (8)
[strallc:3442558] Signal code: Invalid floating point operation (7)
[strallc:3442558] Failing at address: 0x7fea71548120
[strallc:3442558] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fead9442520]
[strallc:3442558] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fea71548120]
[strallc:3442558] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fea714c8c1a]
[strallc:3442558] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fea715683e3]
[strallc:3442558] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fea71264a13]
[strallc:3442558] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fea71320ce5]
[strallc:3442558] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7feac30b52c3]
[strallc:3442558] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7feac30be7f9]
[strallc:3442558] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7feac305f628]
[strallc:3442558] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7feac3062c2d]
[strallc:3442558] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7feac3062ea9]
[strallc:3442558] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fead9fddd23]
[strallc:3442558] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feada749b0f]
[strallc:3442558] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feada7593e5]
[strallc:3442558] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7feafbbe035d]
[strallc:3442558] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feafbbe0585]
[strallc:3442558] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55f4844e53c7]
[strallc:3442558] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7feafbb8325b]
[strallc:3442558] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7feafbb89223]
[strallc:3442558] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7feafbb8b133]
[strallc:3442558] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7feafbb8bcf7]
[strallc:3442558] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests(main+0x4f)[0x55f4844dfeef]
[strallc:3442558] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fead9429d90]
[strallc:3442558] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fead9429e40]
[strallc:3442558] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests(_start+0x25)[0x55f4844e00f5]
[strallc:3442558] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Nov 29 06:22 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.31e-06)

Running unit tests ...

[strallc:3442570] *** Process received signal ***
[strallc:3442570] Signal: Floating point exception (8)
[strallc:3442570] Signal code: Invalid floating point operation (7)
[strallc:3442570] Failing at address: 0x7fba2ef48120
[strallc:3442570] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fba96e42520]
[strallc:3442570] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fba2ef48120]
[strallc:3442570] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fba2eec8c1a]
[strallc:3442570] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fba2ef683e3]
[strallc:3442570] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fba2ec64a13]
[strallc:3442570] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fba2ed20ce5]
[strallc:3442570] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fba80ab52c3]
[strallc:3442570] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fba80abe7f9]
[strallc:3442570] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fba80a5f628]
[strallc:3442570] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fba80a62c2d]
[strallc:3442570] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fba80a62ea9]
[strallc:3442570] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fba974cbd23]
[strallc:3442570] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fba97549b0f]
[strallc:3442570] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fba975593e5]
[strallc:3442570] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbab954735d]
[strallc:3442570] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbab9547585]
[strallc:3442570] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55c0007bbe74]
[strallc:3442570] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fba981c425b]
[strallc:3442570] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fba981ca223]
[strallc:3442570] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fba981cc133]
[strallc:3442570] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fba981cccf7]
[strallc:3442570] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55c0007b7eef]
[strallc:3442570] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fba96e29d90]
[strallc:3442570] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fba96e29e40]
[strallc:3442570] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55c0007b80f5]
[strallc:3442570] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.08 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Nov 29 06:22 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElementUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.93e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.45e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.57e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (9.34e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.32e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.02e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.96e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.97e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.88e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.35e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.09e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.37e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.92e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.01e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000197 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000172 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.24e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.54e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.3e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.49e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.8e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000133 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.56e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.58e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.37e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.15e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.9e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.41e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.55e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.79e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.68e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.79e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.31e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.06e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.07e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.42e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.67e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.12e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.33e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.12e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.53e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.26e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.03e-05 sec)
[strallc:3442582] *** Process received signal ***
[strallc:3442582] Signal: Floating point exception (8)
[strallc:3442582] Signal code: Invalid floating point operation (7)
[strallc:3442582] Failing at address: 0x7fadaff48120
[strallc:3442582] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fae39442520]
[strallc:3442582] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fadaff48120]
[strallc:3442582] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fadafec8c1a]
[strallc:3442582] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fadaff683e3]
[strallc:3442582] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fadafc64a13]
[strallc:3442582] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fadafd20ce5]
[strallc:3442582] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fae01ab52c3]
[strallc:3442582] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fae01abe7f9]
[strallc:3442582] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fae01a5f628]
[strallc:3442582] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fae01a62c2d]
[strallc:3442582] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fae01a62ea9]
[strallc:3442582] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fae39692d23]
[strallc:3442582] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fae39f50b0f]
[strallc:3442582] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fae39f603e5]
[strallc:3442582] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fae3a77935d]
[strallc:3442582] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fae3a779585]
[strallc:3442582] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55f2a6943cb1]
[strallc:3442582] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fae3a71c25b]
[strallc:3442582] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fae3a722223]
[strallc:3442582] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fae3a724133]
[strallc:3442582] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fae3a724cf7]
[strallc:3442582] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests(main+0x4f)[0x55f2a690898f]
[strallc:3442582] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fae39429d90]
[strallc:3442582] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fae39429e40]
[strallc:3442582] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests(_start+0x25)[0x55f2a6908b95]
[strallc:3442582] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.07 sec
----------------------------------------------------------
Test Failed.
"runElementUnitTests" end time: Nov 29 06:22 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.98e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000271 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.9e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.91e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.81e-06 sec)

Total Time: 0.000423 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 29 06:22 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runTensorNormUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.82e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000336 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000171 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.000753 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 29 06:22 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.26e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.33e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.68e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.46e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.45e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.96e-05 sec)

Total Time: 0.000292 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 29 06:22 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runThermostaticUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000157 sec)
[strallc:3442630] *** Process received signal ***
[strallc:3442630] Signal: Floating point exception (8)
[strallc:3442630] Signal code: Invalid floating point operation (7)
[strallc:3442630] Failing at address: 0x7fda82148120
[strallc:3442630] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdaea042520]
[strallc:3442630] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fda82148120]
[strallc:3442630] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fda820c8c1a]
[strallc:3442630] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fda821683e3]
[strallc:3442630] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fda81e64a13]
[strallc:3442630] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fda81f20ce5]
[strallc:3442630] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdad3cb52c3]
[strallc:3442630] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdad3cbe7f9]
[strallc:3442630] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdad3c5f628]
[strallc:3442630] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdad3c62c2d]
[strallc:3442630] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdad3c62ea9]
[strallc:3442630] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdaeb705d23]
[strallc:3442630] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdaeab90b0f]
[strallc:3442630] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdaeaba03e5]
[strallc:3442630] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fdb0c8af35d]
[strallc:3442630] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdb0c8af585]
[strallc:3442630] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x558619def488]
[strallc:3442630] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdaeb7c425b]
[strallc:3442630] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdaeb7ca223]
[strallc:3442630] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdaeb7cc133]
[strallc:3442630] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdaeb7cccf7]
[strallc:3442630] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests(main+0x4f)[0x558619ddd92f]
[strallc:3442630] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdaea029d90]
[strallc:3442630] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdaea029e40]
[strallc:3442630] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests(_start+0x25)[0x558619dddb35]
[strallc:3442630] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.02 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Nov 29 06:22 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElastostaticUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

[strallc:3442642] *** Process received signal ***
[strallc:3442642] Signal: Floating point exception (8)
[strallc:3442642] Signal code: Invalid floating point operation (7)
[strallc:3442642] Failing at address: 0x7fae4b948120
[strallc:3442642] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faeb3842520]
[strallc:3442642] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fae4b948120]
[strallc:3442642] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fae4b8c8c1a]
[strallc:3442642] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fae4b9683e3]
[strallc:3442642] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fae4b664a13]
[strallc:3442642] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fae4b720ce5]
[strallc:3442642] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fae9d4b52c3]
[strallc:3442642] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fae9d4be7f9]
[strallc:3442642] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fae9d45f628]
[strallc:3442642] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fae9d462c2d]
[strallc:3442642] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fae9d462ea9]
[strallc:3442642] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7faeb3f96d23]
[strallc:3442642] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faeb4370b0f]
[strallc:3442642] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7faeb43803e5]
[strallc:3442642] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7faed5faf35d]
[strallc:3442642] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faed5faf585]
[strallc:3442642] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56464ad401f3]
[strallc:3442642] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faed5f5225b]
[strallc:3442642] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faed5f58223]
[strallc:3442642] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7faed5f5a133]
[strallc:3442642] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faed5f5acf7]
[strallc:3442642] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56464ad2e13f]
[strallc:3442642] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faeb3829d90]
[strallc:3442642] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faeb3829e40]
[strallc:3442642] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56464ad2e345]
[strallc:3442642] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.07 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Nov 29 06:22 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.37e-06)

Running unit tests ...

[strallc:3442654] *** Process received signal ***
[strallc:3442654] Signal: Floating point exception (8)
[strallc:3442654] Signal code: Invalid floating point operation (7)
[strallc:3442654] Failing at address: 0x7f7163148120
[strallc:3442654] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f71cb042520]
[strallc:3442654] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7163148120]
[strallc:3442654] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f71630c8c1a]
[strallc:3442654] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f71631683e3]
[strallc:3442654] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7162e64a13]
[strallc:3442654] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7162f20ce5]
[strallc:3442654] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f71b4cb52c3]
[strallc:3442654] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f71b4cbe7f9]
[strallc:3442654] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f71b4c5f628]
[strallc:3442654] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f71b4c62c2d]
[strallc:3442654] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f71b4c62ea9]
[strallc:3442654] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f71cc6e5d23]
[strallc:3442654] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f71cbb90b0f]
[strallc:3442654] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f71cbba03e5]
[strallc:3442654] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f71ed86d35d]
[strallc:3442654] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f71ed86d585]
[strallc:3442654] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5586e38c4863]
[strallc:3442654] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f71cc7c425b]
[strallc:3442654] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f71cc7ca223]
[strallc:3442654] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f71cc7cc133]
[strallc:3442654] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f71cc7cccf7]
[strallc:3442654] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5586e38b0d5f]
[strallc:3442654] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f71cb029d90]
[strallc:3442654] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f71cb029e40]
[strallc:3442654] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5586e38b0f65]
[strallc:3442654] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.07 sec
----------------------------------------------------------
Test Failed.
"runElastic_Tet10UnitTests" end time: Nov 29 06:22 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runThermoelasticUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[strallc:3442666] *** Process received signal ***
[strallc:3442666] Signal: Floating point exception (8)
[strallc:3442666] Signal code: Invalid floating point operation (7)
[strallc:3442666] Failing at address: 0x7f1168148120
[strallc:3442666] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f11d0042520]
[strallc:3442666] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1168148120]
[strallc:3442666] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f11680c8c1a]
[strallc:3442666] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f11681683e3]
[strallc:3442666] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1167e64a13]
[strallc:3442666] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1167f20ce5]
[strallc:3442666] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f11b9cb52c3]
[strallc:3442666] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f11b9cbe7f9]
[strallc:3442666] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f11b9c5f628]
[strallc:3442666] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f11b9c62c2d]
[strallc:3442666] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f11b9c62ea9]
[strallc:3442666] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f11d1705d23]
[strallc:3442666] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f11d0b90b0f]
[strallc:3442666] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f11d0ba03e5]
[strallc:3442666] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f11f2880605]
[strallc:3442666] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x56478142e9e4]
[strallc:3442666] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f11d17c425b]
[strallc:3442666] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f11d17ca223]
[strallc:3442666] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f11d17cc133]
[strallc:3442666] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f11d17cccf7]
[strallc:3442666] [20] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56478142a37f]
[strallc:3442666] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f11d0029d90]
[strallc:3442666] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f11d0029e40]
[strallc:3442666] [23] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x56478142a585]
[strallc:3442666] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Nov 29 06:22 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runAugLagStressUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.51e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000142 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.28e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.71e-05 sec)
[strallc:3442678] *** Process received signal ***
[strallc:3442678] Signal: Floating point exception (8)
[strallc:3442678] Signal code: Invalid floating point operation (7)
[strallc:3442678] Failing at address: 0x7fecd6f48120
[strallc:3442678] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fed35242520]
[strallc:3442678] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fecd6f48120]
[strallc:3442678] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fecd6ec8c1a]
[strallc:3442678] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fecd6f683e3]
[strallc:3442678] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fecd6c64a13]
[strallc:3442678] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fecd6d20ce5]
[strallc:3442678] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fed24cb52c3]
[strallc:3442678] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fed24cbe7f9]
[strallc:3442678] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fed24c5f628]
[strallc:3442678] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fed24c62c2d]
[strallc:3442678] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fed24c62ea9]
[strallc:3442678] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fed36596d23]
[strallc:3442678] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fed3a749b0f]
[strallc:3442678] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fed3a7593e5]
[strallc:3442678] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fed61a2235d]
[strallc:3442678] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fed61a22585]
[strallc:3442678] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x56289775a80e]
[strallc:3442678] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fed619c525b]
[strallc:3442678] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fed619cb223]
[strallc:3442678] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fed619cd133]
[strallc:3442678] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fed619cdcf7]
[strallc:3442678] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests(main+0x4f)[0x562897748a6f]
[strallc:3442678] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fed35229d90]
[strallc:3442678] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fed35229e40]
[strallc:3442678] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests(_start+0x25)[0x562897748c75]
[strallc:3442678] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Nov 29 06:22 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElectrostaticsUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.02e-06)

Running unit tests ...

[strallc:3442690] *** Process received signal ***
[strallc:3442690] Signal: Floating point exception (8)
[strallc:3442690] Signal code: Invalid floating point operation (7)
[strallc:3442690] Failing at address: 0x7f4d1b548120
[strallc:3442690] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4d83442520]
[strallc:3442690] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4d1b548120]
[strallc:3442690] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4d1b4c8c1a]
[strallc:3442690] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4d1b5683e3]
[strallc:3442690] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4d1b264a13]
[strallc:3442690] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4d1b320ce5]
[strallc:3442690] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4d6d0b52c3]
[strallc:3442690] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4d6d0be7f9]
[strallc:3442690] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4d6d05f628]
[strallc:3442690] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4d6d062c2d]
[strallc:3442690] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4d6d062ea9]
[strallc:3442690] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4d83b96d23]
[strallc:3442690] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4d83f90b0f]
[strallc:3442690] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4d83fa03e5]
[strallc:3442690] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4da5bc435d]
[strallc:3442690] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4da5bc4585]
[strallc:3442690] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5564948ccb78]
[strallc:3442690] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4da5b6725b]
[strallc:3442690] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4da5b6d223]
[strallc:3442690] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4da5b6f133]
[strallc:3442690] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4da5b6fcf7]
[strallc:3442690] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5564948c6caf]
[strallc:3442690] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4d83429d90]
[strallc:3442690] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4d83429e40]
[strallc:3442690] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5564948c6eb5]
[strallc:3442690] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runElectrostaticsUnitTests" end time: Nov 29 06:22 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElectroelasticUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.25e-06)

Running unit tests ...

[strallc:3442702] *** Process received signal ***
[strallc:3442702] Signal: Floating point exception (8)
[strallc:3442702] Signal code: Invalid floating point operation (7)
[strallc:3442702] Failing at address: 0x7f57b0348120
[strallc:3442702] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5818242520]
[strallc:3442702] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f57b0348120]
[strallc:3442702] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f57b02c8c1a]
[strallc:3442702] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f57b03683e3]
[strallc:3442702] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f57b0064a13]
[strallc:3442702] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f57b0120ce5]
[strallc:3442702] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5801eb52c3]
[strallc:3442702] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5801ebe7f9]
[strallc:3442702] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5801e5f628]
[strallc:3442702] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5801e62c2d]
[strallc:3442702] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5801e62ea9]
[strallc:3442702] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5819905d23]
[strallc:3442702] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5818d90b0f]
[strallc:3442702] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5818da03e5]
[strallc:3442702] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f583aab235d]
[strallc:3442702] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f583aab2585]
[strallc:3442702] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55f1e59cd960]
[strallc:3442702] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f58199c425b]
[strallc:3442702] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f58199ca223]
[strallc:3442702] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f58199cc133]
[strallc:3442702] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f58199cccf7]
[strallc:3442702] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55f1e59ca8ff]
[strallc:3442702] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5818229d90]
[strallc:3442702] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5818229e40]
[strallc:3442702] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55f1e59cab05]
[strallc:3442702] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runElectroelasticUnitTests" end time: Nov 29 06:22 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.77e-06)

Running unit tests ...

[strallc:3442714] *** Process received signal ***
[strallc:3442714] Signal: Floating point exception (8)
[strallc:3442714] Signal code: Invalid floating point operation (7)
[strallc:3442714] Failing at address: 0x7f5e39b48120
[strallc:3442714] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5ea1a42520]
[strallc:3442714] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5e39b48120]
[strallc:3442714] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5e39ac8c1a]
[strallc:3442714] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5e39b683e3]
[strallc:3442714] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5e39864a13]
[strallc:3442714] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5e39920ce5]
[strallc:3442714] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5e8b6b52c3]
[strallc:3442714] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5e8b6be7f9]
[strallc:3442714] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5e8b65f628]
[strallc:3442714] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5e8b662c2d]
[strallc:3442714] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5e8b662ea9]
[strallc:3442714] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5ea2196d23]
[strallc:3442714] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5ea2590b0f]
[strallc:3442714] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5ea25a03e5]
[strallc:3442714] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f5ec422c605]
[strallc:3442714] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x5607cafdb7c3]
[strallc:3442714] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5ec41d325b]
[strallc:3442714] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5ec41d9223]
[strallc:3442714] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5ec41db133]
[strallc:3442714] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5ec41dbcf7]
[strallc:3442714] [20] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5607cafd84cf]
[strallc:3442714] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5ea1a29d90]
[strallc:3442714] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5ea1a29e40]
[strallc:3442714] [23] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5607cafd86d5]
[strallc:3442714] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Nov 29 06:22 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.17e-06)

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
             time for copying A into supernodes:                0.000080 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000126 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000066 s

TachoSolver: Release
====================
[Passed] (0.000981 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000312 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000016 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.000522 sec)
[strallc:3442726] *** Process received signal ***
[strallc:3442726] Signal: Floating point exception (8)
[strallc:3442726] Signal code: Invalid floating point operation (7)
[strallc:3442726] Failing at address: 0x7fa59b548120
[strallc:3442726] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa600c42520]
[strallc:3442726] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa59b548120]
[strallc:3442726] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa59b4c8c1a]
[strallc:3442726] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa59b5683e3]
[strallc:3442726] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa59b264a13]
[strallc:3442726] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa59b320ce5]
[strallc:3442726] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa5c26b52c3]
[strallc:3442726] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa5c26be7f9]
[strallc:3442726] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa5c265f628]
[strallc:3442726] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa5c2662c2d]
[strallc:3442726] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa5c2662ea9]
[strallc:3442726] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa60174cd23]
[strallc:3442726] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa601262b0f]
[strallc:3442726] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa6012723e5]
[strallc:3442726] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa625f5735d]
[strallc:3442726] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa625f57585]
[strallc:3442726] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x557a6cc700f6]
[strallc:3442726] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa6019c425b]
[strallc:3442726] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa6019ca223]
[strallc:3442726] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa6019cc133]
[strallc:3442726] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa6019cccf7]
[strallc:3442726] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x557a6cc55adf]
[strallc:3442726] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa600c29d90]
[strallc:3442726] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa600c29e40]
[strallc:3442726] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x557a6cc55ce5]
[strallc:3442726] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Nov 29 06:22 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 29 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.64e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000186 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000124 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000178 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000177 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000164 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000126 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000119 sec)
[strallc:3442738] *** Process received signal ***
[strallc:3442738] Signal: Floating point exception (8)
[strallc:3442738] Signal code: Invalid floating point operation (7)
[strallc:3442738] Failing at address: 0x7fd056d48120
[strallc:3442738] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd0b5042520]
[strallc:3442738] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd056d48120]
[strallc:3442738] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd056cc8c1a]
[strallc:3442738] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd056d683e3]
[strallc:3442738] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd056a64a13]
[strallc:3442738] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd056b20ce5]
[strallc:3442738] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd0a4ab52c3]
[strallc:3442738] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd0a4abe7f9]
[strallc:3442738] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd0a4a5f628]
[strallc:3442738] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd0a4a62c2d]
[strallc:3442738] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd0a4a62ea9]
[strallc:3442738] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd0ba8cbd23]
[strallc:3442738] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd0ba949b0f]
[strallc:3442738] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd0ba9593e5]
[strallc:3442738] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd0e188835d]
[strallc:3442738] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd0e1888585]
[strallc:3442738] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55d1f8ac4e09]
[strallc:3442738] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd0c07c425b]
[strallc:3442738] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd0c07ca223]
[strallc:3442738] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd0c07cc133]
[strallc:3442738] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd0c07cccf7]
[strallc:3442738] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55d1f8ab9e1f]
[strallc:3442738] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd0b5029d90]
[strallc:3442738] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd0b5029e40]
[strallc:3442738] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55d1f8aba025]
[strallc:3442738] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressCriterionUnitTests" end time: Nov 29 06:23 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

[strallc:3442750] *** Process received signal ***
[strallc:3442750] Signal: Floating point exception (8)
[strallc:3442750] Signal code: Invalid floating point operation (7)
[strallc:3442750] Failing at address: 0x7f6fc8d48120
[strallc:3442750] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7027042520]
[strallc:3442750] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6fc8d48120]
[strallc:3442750] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6fc8cc8c1a]
[strallc:3442750] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6fc8d683e3]
[strallc:3442750] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6fc8a64a13]
[strallc:3442750] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6fc8b20ce5]
[strallc:3442750] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7016ab52c3]
[strallc:3442750] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7016abe7f9]
[strallc:3442750] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7016a5f628]
[strallc:3442750] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7016a62c2d]
[strallc:3442750] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7016a62ea9]
[strallc:3442750] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f702c905d23]
[strallc:3442750] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7028349b0f]
[strallc:3442750] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f70283593e5]
[strallc:3442750] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f70537b235d]
[strallc:3442750] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f70537b2585]
[strallc:3442750] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x565323dcae95]
[strallc:3442750] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f702c9c425b]
[strallc:3442750] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f702c9ca223]
[strallc:3442750] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f702c9cc133]
[strallc:3442750] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f702c9cccf7]
[strallc:3442750] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x565323dc0fef]
[strallc:3442750] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7027029d90]
[strallc:3442750] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7027029e40]
[strallc:3442750] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x565323dc11f5]
[strallc:3442750] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Nov 29 06:23 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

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
             time for copying A into supernodes:                0.000084 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000139 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000055 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.696 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.0256 sec)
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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000111 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000062 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000084 s
             total time spent:                                  0.000125 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000074 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000072 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000056 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000033 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.307357e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.85824706e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     6.57252031e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.53477231e-12
1.00000000e-04     8.76490047e+00     8.76490047e+00     8.44320169e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     8.00895350e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     6.95586344e-09
TachoSolver: Release
====================
[Passed] (0.249 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0311 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000027 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0257 sec)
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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000078 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000088 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000057 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000119 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.471050e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     9.28590538e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.09645626e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     3.00950376e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     4.52522464e-11
1.00000000e-05     2.24863477e+00     2.24863477e+00     3.78506115e-11
1.00000000e-06     2.24863477e+00     2.24863478e+00     9.25841714e-09
TachoSolver: Release
====================
[Passed] (0.244 sec)

Total Time: 1.27 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.48 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 29 06:23 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.46e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.00015 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.66e-05 sec)
[strallc:3442774] *** Process received signal ***
[strallc:3442774] Signal: Floating point exception (8)
[strallc:3442774] Signal code: Invalid floating point operation (7)
[strallc:3442774] Failing at address: 0x7f582db48120
[strallc:3442774] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5895a42520]
[strallc:3442774] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f582db48120]
[strallc:3442774] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f582dac8c1a]
[strallc:3442774] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f582db683e3]
[strallc:3442774] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f582d864a13]
[strallc:3442774] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f582d920ce5]
[strallc:3442774] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f587f6b52c3]
[strallc:3442774] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f587f6be7f9]
[strallc:3442774] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f587f65f628]
[strallc:3442774] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f587f662c2d]
[strallc:3442774] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f587f662ea9]
[strallc:3442774] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5897105d23]
[strallc:3442774] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5896590b0f]
[strallc:3442774] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f58965a03e5]
[strallc:3442774] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f58b828335d]
[strallc:3442774] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f58b8283585]
[strallc:3442774] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5613d5303e0b]
[strallc:3442774] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f58971c425b]
[strallc:3442774] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f58971ca223]
[strallc:3442774] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f58971cc133]
[strallc:3442774] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f58971cccf7]
[strallc:3442774] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5613d52ed2cf]
[strallc:3442774] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5895a29d90]
[strallc:3442774] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5895a29e40]
[strallc:3442774] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5613d52ed4d5]
[strallc:3442774] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runElastostaticTotalLagrangianUnitTests" end time: Nov 29 06:23 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.57e-06)

Running unit tests ...

[strallc:3442786] *** Process received signal ***
[strallc:3442786] Signal: Floating point exception (8)
[strallc:3442786] Signal code: Invalid floating point operation (7)
[strallc:3442786] Failing at address: 0x7f62ce948120
[strallc:3442786] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6336842520]
[strallc:3442786] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f62ce948120]
[strallc:3442786] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f62ce8c8c1a]
[strallc:3442786] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f62ce9683e3]
[strallc:3442786] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f62ce664a13]
[strallc:3442786] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f62ce720ce5]
[strallc:3442786] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f63204b52c3]
[strallc:3442786] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f63204be7f9]
[strallc:3442786] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f632045f628]
[strallc:3442786] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6320462c2d]
[strallc:3442786] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6320462ea9]
[strallc:3442786] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6337f05d23]
[strallc:3442786] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6337390b0f]
[strallc:3442786] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f63373a03e5]
[strallc:3442786] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f635908635d]
[strallc:3442786] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6359086585]
[strallc:3442786] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55fc58f12d01]
[strallc:3442786] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6337fc425b]
[strallc:3442786] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6337fca223]
[strallc:3442786] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6337fcc133]
[strallc:3442786] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6337fcccf7]
[strallc:3442786] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55fc58eef92f]
[strallc:3442786] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6336829d90]
[strallc:3442786] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6336829e40]
[strallc:3442786] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55fc58eefb35]
[strallc:3442786] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 29 06:23 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:3442798] *** Process received signal ***
[strallc:3442798] Signal: Floating point exception (8)
[strallc:3442798] Signal code: Invalid floating point operation (7)
[strallc:3442798] Failing at address: 0x7fa158b48120
[strallc:3442798] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa1b6e42520]
[strallc:3442798] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa158b48120]
[strallc:3442798] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa158ac8c1a]
[strallc:3442798] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa158b683e3]
[strallc:3442798] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa158864a13]
[strallc:3442798] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa158920ce5]
[strallc:3442798] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa1a68b52c3]
[strallc:3442798] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa1a68be7f9]
[strallc:3442798] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa1a685f628]
[strallc:3442798] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa1a6862c2d]
[strallc:3442798] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa1a6862ea9]
[strallc:3442798] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa1b8196d23]
[strallc:3442798] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa1bc349b0f]
[strallc:3442798] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa1bc3593e5]
[strallc:3442798] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa1e35c235d]
[strallc:3442798] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa1e35c2585]
[strallc:3442798] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55b02ab31ad3]
[strallc:3442798] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa1e356525b]
[strallc:3442798] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa1e356b223]
[strallc:3442798] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa1e356d133]
[strallc:3442798] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa1e356dcf7]
[strallc:3442798] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55b02ab201ff]
[strallc:3442798] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa1b6e29d90]
[strallc:3442798] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa1b6e29e40]
[strallc:3442798] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55b02ab20405]
[strallc:3442798] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Nov 29 06:23 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runTachoSolverUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8.92e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 8.8917e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.159e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000073 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000125 s

ExternalInterface:: factorize time 0.000151316
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000381417
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000013 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000321864
tacho:: relative error = 4.76369e-16
tacho PASS 
TachoSolver: Release
====================
testing double type (non-symmetric matrix)--------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 4.9231e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.848e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000052 s

ExternalInterface:: factorize time 6.6059e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000040 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000363256
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000017 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000345842
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00228 sec)

Total Time: 0.00237 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.15 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 29 06:23 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runMeshMapUnitTests" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0117 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00749 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00464 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00224 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00651 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000155 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.71e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00622 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00607 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00573 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00294 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00679 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00641 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00349 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00674 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.09 sec)

Total Time: 8.41 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.55 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Nov 29 06:23 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 29 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.9e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.3e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.3e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000126 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.5e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (2.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.4e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.6e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.5e-05 sec)

Total Time: 0.000611 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 29 06:23 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 29 06:23 MST
