Start testing: Nov 28 06:21 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 28 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.5e-06)

Running unit tests ...

[strallc:1824562] *** Process received signal ***
[strallc:1824562] Signal: Floating point exception (8)
[strallc:1824562] Signal code: Invalid floating point operation (7)
[strallc:1824562] Failing at address: 0x7f34d8548120
[strallc:1824562] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3540442520]
[strallc:1824562] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f34d8548120]
[strallc:1824562] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f34d84c8c1a]
[strallc:1824562] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f34d85683e3]
[strallc:1824562] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f34d8264a13]
[strallc:1824562] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f34d8320ce5]
[strallc:1824562] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f352a0b52c3]
[strallc:1824562] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f352a0be7f9]
[strallc:1824562] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f352a05f628]
[strallc:1824562] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f352a062c2d]
[strallc:1824562] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f352a062ea9]
[strallc:1824562] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3541adcd23]
[strallc:1824562] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3540f90b0f]
[strallc:1824562] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3540fa03e5]
[strallc:1824562] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3562c5935d]
[strallc:1824562] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3562c59585]
[strallc:1824562] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_08fa5471_181654918createSquareMatrixEv+0xfa)[0x5557b07e894a]
[strallc:1824562] [17] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5557b07ea1bd]
[strallc:1824562] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3541bc425b]
[strallc:1824562] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3541bca223]
[strallc:1824562] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3541bcc133]
[strallc:1824562] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3541bcccf7]
[strallc:1824562] [22] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5557b07b435f]
[strallc:1824562] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3540429d90]
[strallc:1824562] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3540429e40]
[strallc:1824562] [25] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5557b07b4565]
[strallc:1824562] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 28 06:22 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runBLASUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.00019 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.14e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.664 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.3e-05 sec)
[strallc:1824574] *** Process received signal ***
[strallc:1824574] Signal: Floating point exception (8)
[strallc:1824574] Signal code: Invalid floating point operation (7)
[strallc:1824574] Failing at address: 0x7f8023f48120
[strallc:1824574] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f80a3c42520]
[strallc:1824574] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8023f48120]
[strallc:1824574] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8023ec8c1a]
[strallc:1824574] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8023f683e3]
[strallc:1824574] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8023c64a13]
[strallc:1824574] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8023d20ce5]
[strallc:1824574] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f80266b52c3]
[strallc:1824574] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f80266be7f9]
[strallc:1824574] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f802665f628]
[strallc:1824574] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8026662c2d]
[strallc:1824574] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8026662ea9]
[strallc:1824574] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f80a4292d23]
[strallc:1824574] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f80a8b49b0f]
[strallc:1824574] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f80a8b593e5]
[strallc:1824574] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f80aedee35d]
[strallc:1824574] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f80aedee585]
[strallc:1824574] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55615eb44da8]
[strallc:1824574] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f80aed9125b]
[strallc:1824574] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f80aed97223]
[strallc:1824574] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f80aed99133]
[strallc:1824574] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f80aed99cf7]
[strallc:1824574] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests(main+0x4f)[0x55615eb4308f]
[strallc:1824574] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f80a3c29d90]
[strallc:1824574] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f80a3c29e40]
[strallc:1824574] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BLASUnitTests(_start+0x25)[0x55615eb43295]
[strallc:1824574] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 28 06:22 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElectroThermalUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

[strallc:1824587] *** Process received signal ***
[strallc:1824587] Signal: Floating point exception (8)
[strallc:1824587] Signal code: Invalid floating point operation (7)
[strallc:1824587] Failing at address: 0x7fc336548120
[strallc:1824587] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc39e442520]
[strallc:1824587] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc336548120]
[strallc:1824587] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc3364c8c1a]
[strallc:1824587] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc3365683e3]
[strallc:1824587] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc336264a13]
[strallc:1824587] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc336320ce5]
[strallc:1824587] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc3880b52c3]
[strallc:1824587] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc3880be7f9]
[strallc:1824587] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc38805f628]
[strallc:1824587] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc388062c2d]
[strallc:1824587] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc388062ea9]
[strallc:1824587] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc39efddd23]
[strallc:1824587] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc39f749b0f]
[strallc:1824587] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc39f7593e5]
[strallc:1824587] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc3c0cd335d]
[strallc:1824587] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc3c0cd3585]
[strallc:1824587] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55d08d6680a2]
[strallc:1824587] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc3c0b4325b]
[strallc:1824587] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc3c0b49223]
[strallc:1824587] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc3c0b4b133]
[strallc:1824587] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc3c0b4bcf7]
[strallc:1824587] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55d08d6602ef]
[strallc:1824587] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc39e429d90]
[strallc:1824587] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc39e429e40]
[strallc:1824587] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55d08d6604f5]
[strallc:1824587] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 28 06:22 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000316 sec)
[strallc:1824599] *** Process received signal ***
[strallc:1824599] Signal: Floating point exception (8)
[strallc:1824599] Signal code: Invalid floating point operation (7)
[strallc:1824599] Failing at address: 0x7f29c7d48120
[strallc:1824599] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2a2fc42520]
[strallc:1824599] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f29c7d48120]
[strallc:1824599] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f29c7cc8c1a]
[strallc:1824599] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f29c7d683e3]
[strallc:1824599] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f29c7a64a13]
[strallc:1824599] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f29c7b20ce5]
[strallc:1824599] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2a198b52c3]
[strallc:1824599] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2a198be7f9]
[strallc:1824599] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2a1985f628]
[strallc:1824599] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2a19862c2d]
[strallc:1824599] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2a19862ea9]
[strallc:1824599] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2a30396d23]
[strallc:1824599] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2a30790b0f]
[strallc:1824599] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2a307a03e5]
[strallc:1824599] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2a523dc35d]
[strallc:1824599] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2a523dc585]
[strallc:1824599] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55da12bb1408]
[strallc:1824599] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2a5237f25b]
[strallc:1824599] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2a52385223]
[strallc:1824599] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2a52387133]
[strallc:1824599] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2a52387cf7]
[strallc:1824599] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55da12ba88ff]
[strallc:1824599] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2a2fc29d90]
[strallc:1824599] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2a2fc29e40]
[strallc:1824599] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55da12ba8b05]
[strallc:1824599] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.09 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Nov 28 06:22 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.62e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000165 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000109 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.81e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.72e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.36e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.19e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.22e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.25e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.21e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.02e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000108 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.11e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.8e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.59e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.7e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.39e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.37e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)

Total Time: 0.00147 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.15 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 28 06:22 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.37e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000372 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.44e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000246 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00101 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00101 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000117 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000434 sec)

Total Time: 0.00357 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 28 06:22 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runMaterialBasisUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000225 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.48e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000151 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000117 sec)

Total Time: 0.000636 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 28 06:22 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runReadDataUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.17e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.4e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.6e-05 sec)
[strallc:1824647] *** Process received signal ***
[strallc:1824647] Signal: Floating point exception (8)
[strallc:1824647] Signal code: Invalid floating point operation (7)
[strallc:1824647] Failing at address: 0x7f947f948120
[strallc:1824647] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f94e7842520]
[strallc:1824647] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f947f948120]
[strallc:1824647] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f947f8c8c1a]
[strallc:1824647] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f947f9683e3]
[strallc:1824647] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f947f664a13]
[strallc:1824647] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f947f720ce5]
[strallc:1824647] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f94d14b52c3]
[strallc:1824647] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f94d14be7f9]
[strallc:1824647] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f94d145f628]
[strallc:1824647] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f94d1462c2d]
[strallc:1824647] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f94d1462ea9]
[strallc:1824647] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9509f1bd23]
[strallc:1824647] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f94e8b49b0f]
[strallc:1824647] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f94e8b593e5]
[strallc:1824647] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f950a08335d]
[strallc:1824647] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f950a083585]
[strallc:1824647] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55cc713ef3c7]
[strallc:1824647] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f950a02625b]
[strallc:1824647] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f950a02c223]
[strallc:1824647] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f950a02e133]
[strallc:1824647] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f950a02ecf7]
[strallc:1824647] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests(main+0x4f)[0x55cc713e9eef]
[strallc:1824647] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f94e7829d90]
[strallc:1824647] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f94e7829e40]
[strallc:1824647] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ReadDataUnitTests(_start+0x25)[0x55cc713ea0f5]
[strallc:1824647] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 28 06:22 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.24e-06)

Running unit tests ...

[strallc:1824659] *** Process received signal ***
[strallc:1824659] Signal: Floating point exception (8)
[strallc:1824659] Signal code: Invalid floating point operation (7)
[strallc:1824659] Failing at address: 0x7f4b39948120
[strallc:1824659] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4ba1842520]
[strallc:1824659] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4b39948120]
[strallc:1824659] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4b398c8c1a]
[strallc:1824659] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4b399683e3]
[strallc:1824659] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4b39664a13]
[strallc:1824659] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4b39720ce5]
[strallc:1824659] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4b8b4b52c3]
[strallc:1824659] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4b8b4be7f9]
[strallc:1824659] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4b8b45f628]
[strallc:1824659] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4b8b462c2d]
[strallc:1824659] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4b8b462ea9]
[strallc:1824659] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4ba1f96d23]
[strallc:1824659] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4ba2390b0f]
[strallc:1824659] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4ba23a03e5]
[strallc:1824659] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4bc402935d]
[strallc:1824659] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4bc4029585]
[strallc:1824659] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55a8de1ece74]
[strallc:1824659] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4bc3fcc25b]
[strallc:1824659] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4bc3fd2223]
[strallc:1824659] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4bc3fd4133]
[strallc:1824659] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4bc3fd4cf7]
[strallc:1824659] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55a8de1e8eef]
[strallc:1824659] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4ba1829d90]
[strallc:1824659] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4ba1829e40]
[strallc:1824659] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55a8de1e90f5]
[strallc:1824659] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 28 06:22 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElementUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.12e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.95e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.63e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000111 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.47e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.02e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.02e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.84e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.95e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.33e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.55e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (2.97e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.79e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.88e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000197 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000171 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.21e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.56e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.54e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.42e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.84e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000132 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.43e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.51e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.27e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.89e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.51e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.76e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.83e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.86e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.31e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.14e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (7.02e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.63e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.14e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.08e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.38e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.32e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.64e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.4e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.25e-05 sec)
[strallc:1824671] *** Process received signal ***
[strallc:1824671] Signal: Floating point exception (8)
[strallc:1824671] Signal code: Invalid floating point operation (7)
[strallc:1824671] Failing at address: 0x7ff15e548120
[strallc:1824671] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff1e7a42520]
[strallc:1824671] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff15e548120]
[strallc:1824671] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff15e4c8c1a]
[strallc:1824671] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff15e5683e3]
[strallc:1824671] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff15e264a13]
[strallc:1824671] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff15e320ce5]
[strallc:1824671] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff1b00b52c3]
[strallc:1824671] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff1b00be7f9]
[strallc:1824671] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff1b005f628]
[strallc:1824671] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff1b0062c2d]
[strallc:1824671] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff1b0062ea9]
[strallc:1824671] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff1e7c92d23]
[strallc:1824671] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff1e8556b0f]
[strallc:1824671] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff1e85663e5]
[strallc:1824671] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff1e8d8b35d]
[strallc:1824671] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff1e8d8b585]
[strallc:1824671] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55cbaaf65cb1]
[strallc:1824671] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff1e8d2e25b]
[strallc:1824671] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff1e8d34223]
[strallc:1824671] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff1e8d36133]
[strallc:1824671] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff1e8d36cf7]
[strallc:1824671] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests(main+0x4f)[0x55cbaaf2a98f]
[strallc:1824671] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff1e7a29d90]
[strallc:1824671] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff1e7a29e40]
[strallc:1824671] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElementUnitTests(_start+0x25)[0x55cbaaf2ab95]
[strallc:1824671] *** End of error message ***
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
"runElementUnitTests" end time: Nov 28 06:22 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.08e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000263 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (7.06e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.87e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.88e-06 sec)

Total Time: 0.000438 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 28 06:22 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runTensorNormUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.98e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000319 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000172 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000156 sec)

Total Time: 0.000756 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 28 06:22 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (4.13e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.66e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.48e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.47e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.91e-05 sec)

Total Time: 0.0003 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 28 06:22 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runThermostaticUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000155 sec)
[strallc:1824719] *** Process received signal ***
[strallc:1824719] Signal: Floating point exception (8)
[strallc:1824719] Signal code: Invalid floating point operation (7)
[strallc:1824719] Failing at address: 0x7fc2a0148120
[strallc:1824719] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc308042520]
[strallc:1824719] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc2a0148120]
[strallc:1824719] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc2a00c8c1a]
[strallc:1824719] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc2a01683e3]
[strallc:1824719] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc29fe64a13]
[strallc:1824719] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc29ff20ce5]
[strallc:1824719] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc2f1cb52c3]
[strallc:1824719] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc2f1cbe7f9]
[strallc:1824719] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc2f1c5f628]
[strallc:1824719] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc2f1c62c2d]
[strallc:1824719] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc2f1c62ea9]
[strallc:1824719] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc3096d8d23]
[strallc:1824719] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc308b90b0f]
[strallc:1824719] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc308ba03e5]
[strallc:1824719] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc32a85535d]
[strallc:1824719] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc32a855585]
[strallc:1824719] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562deb533488]
[strallc:1824719] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc3097c425b]
[strallc:1824719] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc3097ca223]
[strallc:1824719] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc3097cc133]
[strallc:1824719] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc3097cccf7]
[strallc:1824719] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests(main+0x4f)[0x562deb52192f]
[strallc:1824719] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc308029d90]
[strallc:1824719] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc308029e40]
[strallc:1824719] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermostaticUnitTests(_start+0x25)[0x562deb521b35]
[strallc:1824719] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 28 06:22 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElastostaticUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.99e-06)

Running unit tests ...

[strallc:1824731] *** Process received signal ***
[strallc:1824731] Signal: Floating point exception (8)
[strallc:1824731] Signal code: Invalid floating point operation (7)
[strallc:1824731] Failing at address: 0x7fa8f9348120
[strallc:1824731] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa961242520]
[strallc:1824731] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa8f9348120]
[strallc:1824731] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa8f92c8c1a]
[strallc:1824731] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa8f93683e3]
[strallc:1824731] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa8f9064a13]
[strallc:1824731] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa8f9120ce5]
[strallc:1824731] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa94aeb52c3]
[strallc:1824731] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa94aebe7f9]
[strallc:1824731] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa94ae5f628]
[strallc:1824731] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa94ae62c2d]
[strallc:1824731] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa94ae62ea9]
[strallc:1824731] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa9628e5d23]
[strallc:1824731] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa961d90b0f]
[strallc:1824731] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa961da03e5]
[strallc:1824731] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa983a6535d]
[strallc:1824731] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa983a65585]
[strallc:1824731] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55fc6d9521f3]
[strallc:1824731] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa9629c425b]
[strallc:1824731] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa9629ca223]
[strallc:1824731] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa9629cc133]
[strallc:1824731] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa9629cccf7]
[strallc:1824731] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55fc6d94013f]
[strallc:1824731] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa961229d90]
[strallc:1824731] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa961229e40]
[strallc:1824731] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55fc6d940345]
[strallc:1824731] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 28 06:22 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

[strallc:1824743] *** Process received signal ***
[strallc:1824743] Signal: Floating point exception (8)
[strallc:1824743] Signal code: Invalid floating point operation (7)
[strallc:1824743] Failing at address: 0x7f1af0348120
[strallc:1824743] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1b58242520]
[strallc:1824743] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1af0348120]
[strallc:1824743] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1af02c8c1a]
[strallc:1824743] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1af03683e3]
[strallc:1824743] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1af0064a13]
[strallc:1824743] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1af0120ce5]
[strallc:1824743] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1b41eb52c3]
[strallc:1824743] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1b41ebe7f9]
[strallc:1824743] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1b41e5f628]
[strallc:1824743] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1b41e62c2d]
[strallc:1824743] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1b41e62ea9]
[strallc:1824743] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1b58996d23]
[strallc:1824743] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1b58d90b0f]
[strallc:1824743] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1b58da03e5]
[strallc:1824743] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1b7a9f035d]
[strallc:1824743] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1b7a9f0585]
[strallc:1824743] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55c24239f863]
[strallc:1824743] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1b7a99325b]
[strallc:1824743] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1b7a999223]
[strallc:1824743] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1b7a99b133]
[strallc:1824743] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1b7a99bcf7]
[strallc:1824743] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55c24238bd5f]
[strallc:1824743] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1b58229d90]
[strallc:1824743] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1b58229e40]
[strallc:1824743] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55c24238bf65]
[strallc:1824743] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 28 06:22 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runThermoelasticUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:1824755] *** Process received signal ***
[strallc:1824755] Signal: Floating point exception (8)
[strallc:1824755] Signal code: Invalid floating point operation (7)
[strallc:1824755] Failing at address: 0x7fa74a348120
[strallc:1824755] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa7b2242520]
[strallc:1824755] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa74a348120]
[strallc:1824755] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa74a2c8c1a]
[strallc:1824755] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa74a3683e3]
[strallc:1824755] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa74a064a13]
[strallc:1824755] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa74a120ce5]
[strallc:1824755] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa79beb52c3]
[strallc:1824755] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa79bebe7f9]
[strallc:1824755] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa79be5f628]
[strallc:1824755] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa79be62c2d]
[strallc:1824755] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa79be62ea9]
[strallc:1824755] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa7b28cbd23]
[strallc:1824755] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa7b2949b0f]
[strallc:1824755] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa7b29593e5]
[strallc:1824755] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fa7d494f605]
[strallc:1824755] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x559c209379e4]
[strallc:1824755] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa7b35c425b]
[strallc:1824755] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa7b35ca223]
[strallc:1824755] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa7b35cc133]
[strallc:1824755] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa7b35cccf7]
[strallc:1824755] [20] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x559c2093337f]
[strallc:1824755] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa7b2229d90]
[strallc:1824755] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa7b2229e40]
[strallc:1824755] [23] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x559c20933585]
[strallc:1824755] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 28 06:22 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runAugLagStressUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.97e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000145 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.08e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.61e-05 sec)
[strallc:1824767] *** Process received signal ***
[strallc:1824767] Signal: Floating point exception (8)
[strallc:1824767] Signal code: Invalid floating point operation (7)
[strallc:1824767] Failing at address: 0x7f5a15b48120
[strallc:1824767] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5a73e42520]
[strallc:1824767] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5a15b48120]
[strallc:1824767] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5a15ac8c1a]
[strallc:1824767] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5a15b683e3]
[strallc:1824767] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5a15864a13]
[strallc:1824767] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5a15920ce5]
[strallc:1824767] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5a638b52c3]
[strallc:1824767] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5a638be7f9]
[strallc:1824767] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5a6385f628]
[strallc:1824767] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5a63862c2d]
[strallc:1824767] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5a63862ea9]
[strallc:1824767] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5a7f470d23]
[strallc:1824767] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5a79749b0f]
[strallc:1824767] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5a797593e5]
[strallc:1824767] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5aa06e435d]
[strallc:1824767] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5aa06e4585]
[strallc:1824767] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x559fd9b3a80e]
[strallc:1824767] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5aa055425b]
[strallc:1824767] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5aa055a223]
[strallc:1824767] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5aa055c133]
[strallc:1824767] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5aa055ccf7]
[strallc:1824767] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests(main+0x4f)[0x559fd9b28a6f]
[strallc:1824767] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5a73e29d90]
[strallc:1824767] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5a73e29e40]
[strallc:1824767] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressUnitTests(_start+0x25)[0x559fd9b28c75]
[strallc:1824767] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 28 06:22 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElectrostaticsUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.91e-06)

Running unit tests ...

[strallc:1824779] *** Process received signal ***
[strallc:1824779] Signal: Floating point exception (8)
[strallc:1824779] Signal code: Invalid floating point operation (7)
[strallc:1824779] Failing at address: 0x7f12d9348120
[strallc:1824779] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1341242520]
[strallc:1824779] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f12d9348120]
[strallc:1824779] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12d92c8c1a]
[strallc:1824779] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12d93683e3]
[strallc:1824779] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f12d9064a13]
[strallc:1824779] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f12d9120ce5]
[strallc:1824779] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f132aeb52c3]
[strallc:1824779] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f132aebe7f9]
[strallc:1824779] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f132ae5f628]
[strallc:1824779] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f132ae62c2d]
[strallc:1824779] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f132ae62ea9]
[strallc:1824779] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f13418cbd23]
[strallc:1824779] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1341949b0f]
[strallc:1824779] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f13419593e5]
[strallc:1824779] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f136397435d]
[strallc:1824779] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1363974585]
[strallc:1824779] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55818989db78]
[strallc:1824779] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f13425c425b]
[strallc:1824779] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f13425ca223]
[strallc:1824779] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f13425cc133]
[strallc:1824779] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f13425cccf7]
[strallc:1824779] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x558189897caf]
[strallc:1824779] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1341229d90]
[strallc:1824779] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1341229e40]
[strallc:1824779] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x558189897eb5]
[strallc:1824779] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 28 06:22 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElectroelasticUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-06)

Running unit tests ...

[strallc:1824791] *** Process received signal ***
[strallc:1824791] Signal: Floating point exception (8)
[strallc:1824791] Signal code: Invalid floating point operation (7)
[strallc:1824791] Failing at address: 0x7f24cd148120
[strallc:1824791] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2535042520]
[strallc:1824791] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f24cd148120]
[strallc:1824791] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f24cd0c8c1a]
[strallc:1824791] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f24cd1683e3]
[strallc:1824791] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f24cce64a13]
[strallc:1824791] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f24ccf20ce5]
[strallc:1824791] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f251ecb52c3]
[strallc:1824791] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f251ecbe7f9]
[strallc:1824791] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f251ec5f628]
[strallc:1824791] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f251ec62c2d]
[strallc:1824791] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f251ec62ea9]
[strallc:1824791] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f25356cbd23]
[strallc:1824791] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2535749b0f]
[strallc:1824791] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f25357593e5]
[strallc:1824791] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f255776c35d]
[strallc:1824791] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f255776c585]
[strallc:1824791] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x5586190b9960]
[strallc:1824791] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f25363c425b]
[strallc:1824791] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f25363ca223]
[strallc:1824791] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f25363cc133]
[strallc:1824791] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f25363cccf7]
[strallc:1824791] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5586190b68ff]
[strallc:1824791] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2535029d90]
[strallc:1824791] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2535029e40]
[strallc:1824791] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5586190b6b05]
[strallc:1824791] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 28 06:22 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-06)

Running unit tests ...

[strallc:1824803] *** Process received signal ***
[strallc:1824803] Signal: Floating point exception (8)
[strallc:1824803] Signal code: Invalid floating point operation (7)
[strallc:1824803] Failing at address: 0x7f9c9b748120
[strallc:1824803] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9d03642520]
[strallc:1824803] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9c9b748120]
[strallc:1824803] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9c9b6c8c1a]
[strallc:1824803] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9c9b7683e3]
[strallc:1824803] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9c9b464a13]
[strallc:1824803] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9c9b520ce5]
[strallc:1824803] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9ced2b52c3]
[strallc:1824803] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9ced2be7f9]
[strallc:1824803] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9ced25f628]
[strallc:1824803] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9ced262c2d]
[strallc:1824803] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9ced262ea9]
[strallc:1824803] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9d03d96d23]
[strallc:1824803] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9d04190b0f]
[strallc:1824803] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9d041a03e5]
[strallc:1824803] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f9d25e0f605]
[strallc:1824803] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x5598930897c3]
[strallc:1824803] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9d25db625b]
[strallc:1824803] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9d25dbc223]
[strallc:1824803] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9d25dbe133]
[strallc:1824803] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9d25dbecf7]
[strallc:1824803] [20] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5598930864cf]
[strallc:1824803] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9d03629d90]
[strallc:1824803] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9d03629e40]
[strallc:1824803] [23] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5598930866d5]
[strallc:1824803] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 28 06:22 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.74e-06)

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
             time for copying A into supernodes:                0.000081 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000127 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000054 s
             total time spent:                                  0.000066 s

TachoSolver: Release
====================
[Passed] (0.000979 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000316 sec)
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
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000014 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000026 s

TachoSolver: Release
====================
[Passed] (0.000498 sec)
[strallc:1824815] *** Process received signal ***
[strallc:1824815] Signal: Floating point exception (8)
[strallc:1824815] Signal code: Invalid floating point operation (7)
[strallc:1824815] Failing at address: 0x7f1759548120
[strallc:1824815] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f17bec42520]
[strallc:1824815] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1759548120]
[strallc:1824815] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f17594c8c1a]
[strallc:1824815] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f17595683e3]
[strallc:1824815] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1759264a13]
[strallc:1824815] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1759320ce5]
[strallc:1824815] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f17806b52c3]
[strallc:1824815] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f17806be7f9]
[strallc:1824815] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f178065f628]
[strallc:1824815] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1780662c2d]
[strallc:1824815] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1780662ea9]
[strallc:1824815] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f17bf396d23]
[strallc:1824815] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f17bf790b0f]
[strallc:1824815] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f17bf7a03e5]
[strallc:1824815] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f17e409d35d]
[strallc:1824815] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f17e409d585]
[strallc:1824815] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x564351d410f6]
[strallc:1824815] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f17c2f3125b]
[strallc:1824815] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f17c2f37223]
[strallc:1824815] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f17c2f39133]
[strallc:1824815] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f17c2f39cf7]
[strallc:1824815] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x564351d26adf]
[strallc:1824815] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f17bec29d90]
[strallc:1824815] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f17bec29e40]
[strallc:1824815] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x564351d26ce5]
[strallc:1824815] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 28 06:22 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.65e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000191 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000135 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000177 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000175 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000163 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000126 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.00012 sec)
[strallc:1824827] *** Process received signal ***
[strallc:1824827] Signal: Floating point exception (8)
[strallc:1824827] Signal code: Invalid floating point operation (7)
[strallc:1824827] Failing at address: 0x7f049cd48120
[strallc:1824827] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f04fb042520]
[strallc:1824827] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f049cd48120]
[strallc:1824827] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f049ccc8c1a]
[strallc:1824827] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f049cd683e3]
[strallc:1824827] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f049ca64a13]
[strallc:1824827] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f049cb20ce5]
[strallc:1824827] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f04eaab52c3]
[strallc:1824827] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f04eaabe7f9]
[strallc:1824827] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f04eaa5f628]
[strallc:1824827] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f04eaa62c2d]
[strallc:1824827] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f04eaa62ea9]
[strallc:1824827] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f05008cbd23]
[strallc:1824827] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0500949b0f]
[strallc:1824827] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f05009593e5]
[strallc:1824827] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f052787135d]
[strallc:1824827] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0527871585]
[strallc:1824827] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x564610e79e09]
[strallc:1824827] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f05067c425b]
[strallc:1824827] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f05067ca223]
[strallc:1824827] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f05067cc133]
[strallc:1824827] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f05067cccf7]
[strallc:1824827] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x564610e6ee1f]
[strallc:1824827] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f04fb029d90]
[strallc:1824827] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f04fb029e40]
[strallc:1824827] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x564610e6f025]
[strallc:1824827] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 28 06:22 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-06)

Running unit tests ...

[strallc:1824839] *** Process received signal ***
[strallc:1824839] Signal: Floating point exception (8)
[strallc:1824839] Signal code: Invalid floating point operation (7)
[strallc:1824839] Failing at address: 0x7fcc9db48120
[strallc:1824839] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fccfbe42520]
[strallc:1824839] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcc9db48120]
[strallc:1824839] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcc9dac8c1a]
[strallc:1824839] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcc9db683e3]
[strallc:1824839] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcc9d864a13]
[strallc:1824839] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcc9d920ce5]
[strallc:1824839] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcceb8b52c3]
[strallc:1824839] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcceb8be7f9]
[strallc:1824839] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcceb85f628]
[strallc:1824839] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcceb862c2d]
[strallc:1824839] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcceb862ea9]
[strallc:1824839] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fccfd196d23]
[strallc:1824839] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcd01349b0f]
[strallc:1824839] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcd013593e5]
[strallc:1824839] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcd2864235d]
[strallc:1824839] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcd28642585]
[strallc:1824839] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x555d806cce95]
[strallc:1824839] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcd0753125b]
[strallc:1824839] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcd07537223]
[strallc:1824839] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcd07539133]
[strallc:1824839] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcd07539cf7]
[strallc:1824839] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x555d806c2fef]
[strallc:1824839] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fccfbe29d90]
[strallc:1824839] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fccfbe29e40]
[strallc:1824839] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x555d806c31f5]
[strallc:1824839] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 28 06:22 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 28 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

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
             time for copying A into supernodes:                0.000087 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000142 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.689 sec)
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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000034 s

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
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000028 s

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
[Passed] (0.0253 sec)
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
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000101 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000047 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000080 s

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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000107 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000030 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000077 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000092 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000115 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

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
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000082 s
             total time spent:                                  0.000122 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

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
[Passed] (0.253 sec)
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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.031 sec)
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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000028 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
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
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000080 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000071 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000100 s
             total time spent:                                  0.000140 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000070 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000107 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000111 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000072 s
             total time spent:                                  0.000090 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000097 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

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
[Passed] (0.263 sec)

Total Time: 1.29 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.52 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 28 06:23 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 28 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.36e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000168 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.75e-05 sec)
[strallc:1824864] *** Process received signal ***
[strallc:1824864] Signal: Floating point exception (8)
[strallc:1824864] Signal code: Invalid floating point operation (7)
[strallc:1824864] Failing at address: 0x7f711e548120
[strallc:1824864] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7186442520]
[strallc:1824864] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f711e548120]
[strallc:1824864] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f711e4c8c1a]
[strallc:1824864] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f711e5683e3]
[strallc:1824864] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f711e264a13]
[strallc:1824864] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f711e320ce5]
[strallc:1824864] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f71700b52c3]
[strallc:1824864] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f71700be7f9]
[strallc:1824864] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f717005f628]
[strallc:1824864] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7170062c2d]
[strallc:1824864] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7170062ea9]
[strallc:1824864] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7186b96d23]
[strallc:1824864] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7186f70b0f]
[strallc:1824864] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7186f803e5]
[strallc:1824864] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f71a8b9635d]
[strallc:1824864] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f71a8b96585]
[strallc:1824864] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x563b49e46e0b]
[strallc:1824864] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f71a8b3925b]
[strallc:1824864] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f71a8b3f223]
[strallc:1824864] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f71a8b41133]
[strallc:1824864] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f71a8b41cf7]
[strallc:1824864] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x563b49e302cf]
[strallc:1824864] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7186429d90]
[strallc:1824864] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7186429e40]
[strallc:1824864] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x563b49e304d5]
[strallc:1824864] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 28 06:23 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 28 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

[strallc:1824876] *** Process received signal ***
[strallc:1824876] Signal: Floating point exception (8)
[strallc:1824876] Signal code: Invalid floating point operation (7)
[strallc:1824876] Failing at address: 0x7fb76a548120
[strallc:1824876] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb7d2442520]
[strallc:1824876] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb76a548120]
[strallc:1824876] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb76a4c8c1a]
[strallc:1824876] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb76a5683e3]
[strallc:1824876] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb76a264a13]
[strallc:1824876] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb76a320ce5]
[strallc:1824876] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb7920b52c3]
[strallc:1824876] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb7920be7f9]
[strallc:1824876] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb79205f628]
[strallc:1824876] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb792062c2d]
[strallc:1824876] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb792062ea9]
[strallc:1824876] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb7d2acbd23]
[strallc:1824876] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb7d2b49b0f]
[strallc:1824876] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb7d2b593e5]
[strallc:1824876] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb7f4b2a35d]
[strallc:1824876] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb7f4b2a585]
[strallc:1824876] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x564d0a368d01]
[strallc:1824876] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb7d37c425b]
[strallc:1824876] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb7d37ca223]
[strallc:1824876] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb7d37cc133]
[strallc:1824876] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb7d37cccf7]
[strallc:1824876] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x564d0a34592f]
[strallc:1824876] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb7d2429d90]
[strallc:1824876] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb7d2429e40]
[strallc:1824876] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x564d0a345b35]
[strallc:1824876] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 28 06:23 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 28 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.79e-06)

Running unit tests ...

[strallc:1824888] *** Process received signal ***
[strallc:1824888] Signal: Floating point exception (8)
[strallc:1824888] Signal code: Invalid floating point operation (7)
[strallc:1824888] Failing at address: 0x7f27b0748120
[strallc:1824888] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f280ea42520]
[strallc:1824888] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f27b0748120]
[strallc:1824888] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f27b06c8c1a]
[strallc:1824888] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f27b07683e3]
[strallc:1824888] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f27b0464a13]
[strallc:1824888] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mkhzdfuad6lptiy7d27y4nwbialajooo/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f27b0520ce5]
[strallc:1824888] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f27fe4b52c3]
[strallc:1824888] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f27fe4be7f9]
[strallc:1824888] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f27fe45f628]
[strallc:1824888] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f27fe462c2d]
[strallc:1824888] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-r5axxnv7nxpcykt6rl2vscs66lt7f2zz/lib/libnetcdf.so.19(nc__create+0x19)[0x7f27fe462ea9]
[strallc:1824888] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2814305d23]
[strallc:1824888] [12] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f280fd49b0f]
[strallc:1824888] [13] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f280fd593e5]
[strallc:1824888] [14] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f283b17535d]
[strallc:1824888] [15] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f283b175585]
[strallc:1824888] [16] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55feaac9dad3]
[strallc:1824888] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f28143c425b]
[strallc:1824888] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f28143ca223]
[strallc:1824888] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f28143cc133]
[strallc:1824888] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vo2zmfhuhrrwjiy4h6natuv43hrglm3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f28143cccf7]
[strallc:1824888] [21] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55feaac8c1ff]
[strallc:1824888] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f280ea29d90]
[strallc:1824888] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f280ea29e40]
[strallc:1824888] [24] /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55feaac8c405]
[strallc:1824888] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.09 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Nov 28 06:23 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runTachoSolverUnitTests" start time: Nov 28 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.4e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 9.1188e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.468e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000072 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000125 s

ExternalInterface:: factorize time 0.000149256
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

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
             time for numeric solve:                            0.000013 s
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
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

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

tacho:: solve time (10) = 0.000375364
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000012 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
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
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

tacho:: solve time (10) = 0.000320859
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

ExternalInterface:: analyze time 4.5818e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.185e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000050 s

ExternalInterface:: factorize time 6.137e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000031 s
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

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000368563
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000018 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000016 s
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
             total time spent:                                  0.000021 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000342305
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00226 sec)

Total Time: 0.00235 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.15 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 28 06:23 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests
"runMeshMapUnitTests" start time: Nov 28 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.64e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0118 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00739 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00461 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00219 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00657 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000149 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.97e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00616 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00609 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00562 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00292 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00675 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00626 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00349 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00671 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.217 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.17 sec)

Total Time: 8.5 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.62 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Nov 28 06:23 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-uk3dh5w/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 28 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (7e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000609 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 28 06:23 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 28 06:23 MST
