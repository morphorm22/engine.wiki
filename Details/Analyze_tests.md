Start testing: Nov 28 03:51 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.72e-06)

Running unit tests ...

[strallc:1095949] *** Process received signal ***
[strallc:1095949] Signal: Floating point exception (8)
[strallc:1095949] Signal code: Invalid floating point operation (7)
[strallc:1095949] Failing at address: 0x7efbf3948120
[strallc:1095949] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efbf8c42520]
[strallc:1095949] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efbf3948120]
[strallc:1095949] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efbf38c8c1a]
[strallc:1095949] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efbf39683e3]
[strallc:1095949] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efbf3664a13]
[strallc:1095949] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efbf3720ce5]
[strallc:1095949] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efbf3cf02c3]
[strallc:1095949] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efbf3cf97f9]
[strallc:1095949] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efbf3c9a628]
[strallc:1095949] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efbf3c9dc2d]
[strallc:1095949] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7efbf3c9dea9]
[strallc:1095949] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7efbf9796d23]
[strallc:1095949] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efc026b148f]
[strallc:1095949] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efc026c0d75]
[strallc:1095949] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efc02791da5]
[strallc:1095949] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efc02792285]
[strallc:1095949] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x56304636f796]
[strallc:1095949] [17] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5630463711ad]
[strallc:1095949] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efc0275e1cb]
[strallc:1095949] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efc02764183]
[strallc:1095949] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efc02766093]
[strallc:1095949] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efc02766c57]
[strallc:1095949] [22] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x563046347b7f]
[strallc:1095949] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efbf8c29d90]
[strallc:1095949] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efbf8c29e40]
[strallc:1095949] [25] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x563046347c75]
[strallc:1095949] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 28 03:51 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runBLASUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (8.09e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (3.07e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.97e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (6.88e-06 sec)
[strallc:1095956] *** Process received signal ***
[strallc:1095956] Signal: Floating point exception (8)
[strallc:1095956] Signal code: Invalid floating point operation (7)
[strallc:1095956] Failing at address: 0x7f9678148120
[strallc:1095956] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9686e42520]
[strallc:1095956] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9678148120]
[strallc:1095956] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f96780c8c1a]
[strallc:1095956] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f96781683e3]
[strallc:1095956] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9677e64a13]
[strallc:1095956] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9677f20ce5]
[strallc:1095956] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f96784b52c3]
[strallc:1095956] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f96784be7f9]
[strallc:1095956] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f967845f628]
[strallc:1095956] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9678462c2d]
[strallc:1095956] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9678462ea9]
[strallc:1095956] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9687470d23]
[strallc:1095956] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f96879aa48f]
[strallc:1095956] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f96879b9d75]
[strallc:1095956] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9688228da5]
[strallc:1095956] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9688229285]
[strallc:1095956] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55c1c32b3ca8]
[strallc:1095956] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9687be01cb]
[strallc:1095956] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9687be6183]
[strallc:1095956] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9687be8093]
[strallc:1095956] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9687be8c57]
[strallc:1095956] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BLASUnitTests(main+0x4f)[0x55c1c32b19af]
[strallc:1095956] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9686e29d90]
[strallc:1095956] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9686e29e40]
[strallc:1095956] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BLASUnitTests(_start+0x25)[0x55c1c32b1aa5]
[strallc:1095956] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 28 03:51 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElectroThermalUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.64e-06)

Running unit tests ...

[strallc:1095963] *** Process received signal ***
[strallc:1095963] Signal: Floating point exception (8)
[strallc:1095963] Signal code: Invalid floating point operation (7)
[strallc:1095963] Failing at address: 0x7f5c60748120
[strallc:1095963] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5c65a42520]
[strallc:1095963] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5c60748120]
[strallc:1095963] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5c606c8c1a]
[strallc:1095963] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5c607683e3]
[strallc:1095963] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5c60464a13]
[strallc:1095963] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5c60520ce5]
[strallc:1095963] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5c60af02c3]
[strallc:1095963] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5c60af97f9]
[strallc:1095963] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5c60a9a628]
[strallc:1095963] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5c60a9dc2d]
[strallc:1095963] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5c60a9dea9]
[strallc:1095963] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5c66573d23]
[strallc:1095963] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5c665e848f]
[strallc:1095963] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5c665f7d75]
[strallc:1095963] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5c6f525da5]
[strallc:1095963] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5c6f526285]
[strallc:1095963] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55eaecad4712]
[strallc:1095963] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5c6f4f21cb]
[strallc:1095963] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5c6f4f8183]
[strallc:1095963] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5c6f4fa093]
[strallc:1095963] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5c6f4fac57]
[strallc:1095963] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55eaecad244f]
[strallc:1095963] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5c65a29d90]
[strallc:1095963] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5c65a29e40]
[strallc:1095963] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55eaecad2545]
[strallc:1095963] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 28 03:51 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.11e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000305 sec)
[strallc:1095970] *** Process received signal ***
[strallc:1095970] Signal: Floating point exception (8)
[strallc:1095970] Signal code: Invalid floating point operation (7)
[strallc:1095970] Failing at address: 0x7f5e0fd48120
[strallc:1095970] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5e15042520]
[strallc:1095970] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5e0fd48120]
[strallc:1095970] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5e0fcc8c1a]
[strallc:1095970] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5e0fd683e3]
[strallc:1095970] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5e0fa64a13]
[strallc:1095970] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5e0fb20ce5]
[strallc:1095970] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5e100f02c3]
[strallc:1095970] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5e100f97f9]
[strallc:1095970] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5e1009a628]
[strallc:1095970] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5e1009dc2d]
[strallc:1095970] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5e1009dea9]
[strallc:1095970] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5e15796d23]
[strallc:1095970] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5e1612048f]
[strallc:1095970] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5e1612fd75]
[strallc:1095970] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5e1ea6cda5]
[strallc:1095970] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5e1ea6d285]
[strallc:1095970] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x562014544d6e]
[strallc:1095970] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5e1e9121cb]
[strallc:1095970] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5e1e918183]
[strallc:1095970] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5e1e91a093]
[strallc:1095970] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5e1e91ac57]
[strallc:1095970] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5620145408df]
[strallc:1095970] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5e15029d90]
[strallc:1095970] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5e15029e40]
[strallc:1095970] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5620145409d5]
[strallc:1095970] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 28 03:51 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.91e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000185 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.52e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.46e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.5e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.23e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.18e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.34e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.7e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.8e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.0002 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.7e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (7.09e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.83e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (7.06e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (7.02e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.55e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (7.12e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.58e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.41e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.33e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.33e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.28e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.29e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.31e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.25e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.29e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.26e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.26e-05 sec)

Total Time: 0.00254 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 28 03:51 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.01e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000381 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (3.65e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000381 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00302 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000314 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00234 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000211 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000553 sec)

Total Time: 0.00754 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 28 03:51 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runMaterialBasisUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.17e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000471 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000158 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.00014 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.00107 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 28 03:51 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runReadDataUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.24e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (9.47e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.46e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.41e-05 sec)
[strallc:1095998] *** Process received signal ***
[strallc:1095998] Signal: Floating point exception (8)
[strallc:1095998] Signal code: Invalid floating point operation (7)
[strallc:1095998] Failing at address: 0x7fed3f348120
[strallc:1095998] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fed44642520]
[strallc:1095998] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fed3f348120]
[strallc:1095998] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fed3f2c8c1a]
[strallc:1095998] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fed3f3683e3]
[strallc:1095998] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fed3f064a13]
[strallc:1095998] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fed3f120ce5]
[strallc:1095998] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fed3f6f02c3]
[strallc:1095998] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fed3f6f97f9]
[strallc:1095998] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fed3f69a628]
[strallc:1095998] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fed3f69dc2d]
[strallc:1095998] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7fed3f69dea9]
[strallc:1095998] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7fed45166d23]
[strallc:1095998] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fed451e848f]
[strallc:1095998] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fed451f7d75]
[strallc:1095998] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fed4dfdfda5]
[strallc:1095998] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fed4dfe0285]
[strallc:1095998] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56509d2eb927]
[strallc:1095998] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fed4dfac1cb]
[strallc:1095998] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fed4dfb2183]
[strallc:1095998] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fed4dfb4093]
[strallc:1095998] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fed4dfb4c57]
[strallc:1095998] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ReadDataUnitTests(main+0x4f)[0x56509d2e757f]
[strallc:1095998] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fed44629d90]
[strallc:1095998] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fed44629e40]
[strallc:1095998] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ReadDataUnitTests(_start+0x25)[0x56509d2e7675]
[strallc:1095998] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 28 03:51 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

[strallc:1096005] *** Process received signal ***
[strallc:1096005] Signal: Floating point exception (8)
[strallc:1096005] Signal code: Invalid floating point operation (7)
[strallc:1096005] Failing at address: 0x7f4fb4d48120
[strallc:1096005] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4fba042520]
[strallc:1096005] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4fb4d48120]
[strallc:1096005] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4fb4cc8c1a]
[strallc:1096005] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4fb4d683e3]
[strallc:1096005] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4fb4a64a13]
[strallc:1096005] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4fb4b20ce5]
[strallc:1096005] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4fb50f02c3]
[strallc:1096005] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4fb50f97f9]
[strallc:1096005] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4fb509a628]
[strallc:1096005] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4fb509dc2d]
[strallc:1096005] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4fb509dea9]
[strallc:1096005] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4fbb114d23]
[strallc:1096005] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4fbb18948f]
[strallc:1096005] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4fbb198d75]
[strallc:1096005] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4fc3ad4da5]
[strallc:1096005] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4fc3ad5285]
[strallc:1096005] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55fec419eb82]
[strallc:1096005] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4fbb2b91cb]
[strallc:1096005] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4fbb2bf183]
[strallc:1096005] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4fbb2c1093]
[strallc:1096005] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4fbb2c1c57]
[strallc:1096005] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55fec419c3df]
[strallc:1096005] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4fba029d90]
[strallc:1096005] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4fba029e40]
[strallc:1096005] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55fec419c4d5]
[strallc:1096005] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 28 03:51 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElementUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.31e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.98e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.1e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.55e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.13e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.33e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.59e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.86e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.06e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.07e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.52e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.05e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.19e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.55e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000186 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000186 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.48e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.19e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.07e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.94e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000138 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.72e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.33e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.81e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.72e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.72e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.34e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.95e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.06e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.27e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.81e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.31e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.51e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.02e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.42e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.54e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.12e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.13e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.46e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.02e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.52e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.58e-05 sec)
[strallc:1096012] *** Process received signal ***
[strallc:1096012] Signal: Floating point exception (8)
[strallc:1096012] Signal code: Invalid floating point operation (7)
[strallc:1096012] Failing at address: 0x7f9f95948120
[strallc:1096012] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9fa3c42520]
[strallc:1096012] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9f95948120]
[strallc:1096012] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9f958c8c1a]
[strallc:1096012] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9f959683e3]
[strallc:1096012] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9f95664a13]
[strallc:1096012] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9f95720ce5]
[strallc:1096012] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9f95cb52c3]
[strallc:1096012] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9f95cbe7f9]
[strallc:1096012] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9f95c5f628]
[strallc:1096012] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9f95c62c2d]
[strallc:1096012] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9f95c62ea9]
[strallc:1096012] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9fa3e92d23]
[strallc:1096012] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9fa478048f]
[strallc:1096012] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9fa478fd75]
[strallc:1096012] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9fa4b16da5]
[strallc:1096012] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9fa4b17285]
[strallc:1096012] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56309c0739a8]
[strallc:1096012] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9fa49bc1cb]
[strallc:1096012] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9fa49c2183]
[strallc:1096012] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9fa49c4093]
[strallc:1096012] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9fa49c4c57]
[strallc:1096012] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElementUnitTests(main+0x4f)[0x56309c049e9f]
[strallc:1096012] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9fa3c29d90]
[strallc:1096012] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9fa3c29e40]
[strallc:1096012] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElementUnitTests(_start+0x25)[0x56309c049f95]
[strallc:1096012] *** End of error message ***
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
"runElementUnitTests" end time: Nov 28 03:51 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000207 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.91e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (2.08e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (7.38e-06 sec)

Total Time: 0.000362 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 28 03:51 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runTensorNormUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.34e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000362 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000133 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.000774 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 28 03:51 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.45e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (1.13e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (5.29e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (4.3e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (3.99e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (2.24e-05 sec)

Total Time: 0.000279 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 28 03:51 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runThermostaticUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.88e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000203 sec)
[strallc:1096040] *** Process received signal ***
[strallc:1096040] Signal: Floating point exception (8)
[strallc:1096040] Signal code: Invalid floating point operation (7)
[strallc:1096040] Failing at address: 0x7fa73ef48120
[strallc:1096040] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa744242520]
[strallc:1096040] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa73ef48120]
[strallc:1096040] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa73eec8c1a]
[strallc:1096040] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa73ef683e3]
[strallc:1096040] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa73ec64a13]
[strallc:1096040] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa73ed20ce5]
[strallc:1096040] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa73f2f02c3]
[strallc:1096040] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa73f2f97f9]
[strallc:1096040] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa73f29a628]
[strallc:1096040] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa73f29dc2d]
[strallc:1096040] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa73f29dea9]
[strallc:1096040] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa744d96d23]
[strallc:1096040] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa74dc9748f]
[strallc:1096040] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa74dca6d75]
[strallc:1096040] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa74dd77da5]
[strallc:1096040] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa74dd78285]
[strallc:1096040] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f6887efc78]
[strallc:1096040] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa74dd441cb]
[strallc:1096040] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa74dd4a183]
[strallc:1096040] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa74dd4c093]
[strallc:1096040] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa74dd4cc57]
[strallc:1096040] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55f6887df1ef]
[strallc:1096040] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa744229d90]
[strallc:1096040] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa744229e40]
[strallc:1096040] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55f6887df2e5]
[strallc:1096040] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 28 03:51 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElastostaticUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.7e-06)

Running unit tests ...

[strallc:1096047] *** Process received signal ***
[strallc:1096047] Signal: Floating point exception (8)
[strallc:1096047] Signal code: Invalid floating point operation (7)
[strallc:1096047] Failing at address: 0x7f262c148120
[strallc:1096047] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2631442520]
[strallc:1096047] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f262c148120]
[strallc:1096047] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f262c0c8c1a]
[strallc:1096047] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f262c1683e3]
[strallc:1096047] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f262be64a13]
[strallc:1096047] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f262bf20ce5]
[strallc:1096047] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f262c4f02c3]
[strallc:1096047] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f262c4f97f9]
[strallc:1096047] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f262c49a628]
[strallc:1096047] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f262c49dc2d]
[strallc:1096047] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f262c49dea9]
[strallc:1096047] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2631b96d23]
[strallc:1096047] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f263252048f]
[strallc:1096047] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f263252fd75]
[strallc:1096047] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f263ae6ada5]
[strallc:1096047] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f263ae6b285]
[strallc:1096047] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557622786323]
[strallc:1096047] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f263ad101cb]
[strallc:1096047] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f263ad16183]
[strallc:1096047] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f263ad18093]
[strallc:1096047] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f263ad18c57]
[strallc:1096047] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55762277611f]
[strallc:1096047] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2631429d90]
[strallc:1096047] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2631429e40]
[strallc:1096047] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticUnitTests(_start+0x25)[0x557622776215]
[strallc:1096047] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 28 03:51 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.54e-06)

Running unit tests ...

[strallc:1096054] *** Process received signal ***
[strallc:1096054] Signal: Floating point exception (8)
[strallc:1096054] Signal code: Invalid floating point operation (7)
[strallc:1096054] Failing at address: 0x7fc474948120
[strallc:1096054] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc479c42520]
[strallc:1096054] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc474948120]
[strallc:1096054] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc4748c8c1a]
[strallc:1096054] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc4749683e3]
[strallc:1096054] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc474664a13]
[strallc:1096054] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc474720ce5]
[strallc:1096054] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc474cf02c3]
[strallc:1096054] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc474cf97f9]
[strallc:1096054] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc474c9a628]
[strallc:1096054] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc474c9dc2d]
[strallc:1096054] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc474c9dea9]
[strallc:1096054] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc47ad22d23]
[strallc:1096054] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc47ada948f]
[strallc:1096054] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc47adb8d75]
[strallc:1096054] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc4836e5da5]
[strallc:1096054] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc4836e6285]
[strallc:1096054] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557178b17273]
[strallc:1096054] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc47aeb91cb]
[strallc:1096054] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc47aebf183]
[strallc:1096054] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc47aec1093]
[strallc:1096054] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc47aec1c57]
[strallc:1096054] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x557178b0295f]
[strallc:1096054] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc479c29d90]
[strallc:1096054] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc479c29e40]
[strallc:1096054] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x557178b02a55]
[strallc:1096054] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 28 03:51 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runThermoelasticUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.48e-06)

Running unit tests ...

[strallc:1096061] *** Process received signal ***
[strallc:1096061] Signal: Floating point exception (8)
[strallc:1096061] Signal code: Invalid floating point operation (7)
[strallc:1096061] Failing at address: 0x7f774d748120
[strallc:1096061] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7752a42520]
[strallc:1096061] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f774d748120]
[strallc:1096061] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f774d6c8c1a]
[strallc:1096061] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f774d7683e3]
[strallc:1096061] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f774d464a13]
[strallc:1096061] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f774d520ce5]
[strallc:1096061] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f774daf02c3]
[strallc:1096061] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f774daf97f9]
[strallc:1096061] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f774da9a628]
[strallc:1096061] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f774da9dc2d]
[strallc:1096061] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f774da9dea9]
[strallc:1096061] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7753596d23]
[strallc:1096061] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f775c49648f]
[strallc:1096061] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f775c4a5d75]
[strallc:1096061] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f775c574540]
[strallc:1096061] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x561b1e929c89]
[strallc:1096061] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f775c5431cb]
[strallc:1096061] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f775c549183]
[strallc:1096061] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f775c54b093]
[strallc:1096061] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f775c54bc57]
[strallc:1096061] [20] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x561b1e92690f]
[strallc:1096061] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7752a29d90]
[strallc:1096061] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7752a29e40]
[strallc:1096061] [23] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x561b1e926a05]
[strallc:1096061] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 28 03:51 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runAugLagStressUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.08e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.83e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.65e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.36e-05 sec)
[strallc:1096068] *** Process received signal ***
[strallc:1096068] Signal: Floating point exception (8)
[strallc:1096068] Signal code: Invalid floating point operation (7)
[strallc:1096068] Failing at address: 0x7fd227548120
[strallc:1096068] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd22ce42520]
[strallc:1096068] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd227548120]
[strallc:1096068] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd2274c8c1a]
[strallc:1096068] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd2275683e3]
[strallc:1096068] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd227264a13]
[strallc:1096068] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd227320ce5]
[strallc:1096068] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd2278f02c3]
[strallc:1096068] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd2278f97f9]
[strallc:1096068] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd22789a628]
[strallc:1096068] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd22789dc2d]
[strallc:1096068] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd22789dea9]
[strallc:1096068] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd22d596d23]
[strallc:1096068] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd22e63148f]
[strallc:1096068] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd22e640d75]
[strallc:1096068] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd236ecfda5]
[strallc:1096068] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd236ed0285]
[strallc:1096068] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562fa3b34138]
[strallc:1096068] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd22e6b91cb]
[strallc:1096068] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd22e6bf183]
[strallc:1096068] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd22e6c1093]
[strallc:1096068] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd22e6c1c57]
[strallc:1096068] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressUnitTests(main+0x4f)[0x562fa3b2a79f]
[strallc:1096068] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd22ce29d90]
[strallc:1096068] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd22ce29e40]
[strallc:1096068] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressUnitTests(_start+0x25)[0x562fa3b2a895]
[strallc:1096068] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 28 03:51 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElectrostaticsUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

[strallc:1096075] *** Process received signal ***
[strallc:1096075] Signal: Floating point exception (8)
[strallc:1096075] Signal code: Invalid floating point operation (7)
[strallc:1096075] Failing at address: 0x7ffac7948120
[strallc:1096075] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffaccc42520]
[strallc:1096075] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffac7948120]
[strallc:1096075] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffac78c8c1a]
[strallc:1096075] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffac79683e3]
[strallc:1096075] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffac7664a13]
[strallc:1096075] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffac7720ce5]
[strallc:1096075] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffac7cf02c3]
[strallc:1096075] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffac7cf97f9]
[strallc:1096075] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffac7c9a628]
[strallc:1096075] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffac7c9dc2d]
[strallc:1096075] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffac7c9dea9]
[strallc:1096075] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffacd773d23]
[strallc:1096075] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffacd7e848f]
[strallc:1096075] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffacd7f7d75]
[strallc:1096075] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffad6710da5]
[strallc:1096075] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffad6711285]
[strallc:1096075] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55bda359c748]
[strallc:1096075] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffad66dd1cb]
[strallc:1096075] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffad66e3183]
[strallc:1096075] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffad66e5093]
[strallc:1096075] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffad66e5c57]
[strallc:1096075] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55bda359790f]
[strallc:1096075] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffaccc29d90]
[strallc:1096075] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffaccc29e40]
[strallc:1096075] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55bda3597a05]
[strallc:1096075] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 28 03:51 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElectroelasticUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.18e-06)

Running unit tests ...

[strallc:1096082] *** Process received signal ***
[strallc:1096082] Signal: Floating point exception (8)
[strallc:1096082] Signal code: Invalid floating point operation (7)
[strallc:1096082] Failing at address: 0x7f1c2b348120
[strallc:1096082] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1c30642520]
[strallc:1096082] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1c2b348120]
[strallc:1096082] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1c2b2c8c1a]
[strallc:1096082] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1c2b3683e3]
[strallc:1096082] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1c2b064a13]
[strallc:1096082] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1c2b120ce5]
[strallc:1096082] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1c2b6f02c3]
[strallc:1096082] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1c2b6f97f9]
[strallc:1096082] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1c2b69a628]
[strallc:1096082] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1c2b69dc2d]
[strallc:1096082] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1c2b69dea9]
[strallc:1096082] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1c31734d23]
[strallc:1096082] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1c317a948f]
[strallc:1096082] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1c317b8d75]
[strallc:1096082] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1c3a0ffda5]
[strallc:1096082] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1c3a100285]
[strallc:1096082] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x563783f97ed3]
[strallc:1096082] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1c318b91cb]
[strallc:1096082] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1c318bf183]
[strallc:1096082] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1c318c1093]
[strallc:1096082] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1c318c1c57]
[strallc:1096082] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x563783f95f5f]
[strallc:1096082] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1c30629d90]
[strallc:1096082] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1c30629e40]
[strallc:1096082] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x563783f96055]
[strallc:1096082] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 28 03:51 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:1096089] *** Process received signal ***
[strallc:1096089] Signal: Floating point exception (8)
[strallc:1096089] Signal code: Invalid floating point operation (7)
[strallc:1096089] Failing at address: 0x7ff78cb48120
[strallc:1096089] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff791e42520]
[strallc:1096089] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff78cb48120]
[strallc:1096089] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff78cac8c1a]
[strallc:1096089] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff78cb683e3]
[strallc:1096089] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff78c864a13]
[strallc:1096089] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff78c920ce5]
[strallc:1096089] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff78cef02c3]
[strallc:1096089] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff78cef97f9]
[strallc:1096089] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff78ce9a628]
[strallc:1096089] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff78ce9dc2d]
[strallc:1096089] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff78ce9dea9]
[strallc:1096089] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff792f14d23]
[strallc:1096089] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff792f8948f]
[strallc:1096089] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff792f98d75]
[strallc:1096089] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7ff79b8d7540]
[strallc:1096089] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55f116bf4562]
[strallc:1096089] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff7930b91cb]
[strallc:1096089] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff7930bf183]
[strallc:1096089] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff7930c1093]
[strallc:1096089] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff7930c1c57]
[strallc:1096089] [20] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55f116bf284f]
[strallc:1096089] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff791e29d90]
[strallc:1096089] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff791e29e40]
[strallc:1096089] [23] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55f116bf2945]
[strallc:1096089] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 28 03:51 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000088 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000042 s

TachoSolver: Release
====================
[Passed] (0.00065 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.00019 sec)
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
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000006 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00018 sec)
[strallc:1096096] *** Process received signal ***
[strallc:1096096] Signal: Floating point exception (8)
[strallc:1096096] Signal code: Invalid floating point operation (7)
[strallc:1096096] Failing at address: 0x7f4edc748120
[strallc:1096096] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4ee1c42520]
[strallc:1096096] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4edc748120]
[strallc:1096096] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4edc6c8c1a]
[strallc:1096096] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4edc7683e3]
[strallc:1096096] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4edc464a13]
[strallc:1096096] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4edc520ce5]
[strallc:1096096] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4edcaf02c3]
[strallc:1096096] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4edcaf97f9]
[strallc:1096096] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4edca9a628]
[strallc:1096096] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4edca9dc2d]
[strallc:1096096] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4edca9dea9]
[strallc:1096096] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4ee2d57d23]
[strallc:1096096] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4ee3a5048f]
[strallc:1096096] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4ee3a5fd75]
[strallc:1096096] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4eec38ada5]
[strallc:1096096] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4eec38b285]
[strallc:1096096] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x557bad9a9b56]
[strallc:1096096] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4ee2eb91cb]
[strallc:1096096] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4ee2ebf183]
[strallc:1096096] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4ee2ec1093]
[strallc:1096096] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4ee2ec1c57]
[strallc:1096096] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x557bad99bfff]
[strallc:1096096] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4ee1c29d90]
[strallc:1096096] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4ee1c29e40]
[strallc:1096096] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x557bad99c0f5]
[strallc:1096096] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 28 03:51 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.18e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000279 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (7.92e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000134 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (5.86e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.37e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.95e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.87e-05 sec)
[strallc:1096103] *** Process received signal ***
[strallc:1096103] Signal: Floating point exception (8)
[strallc:1096103] Signal code: Invalid floating point operation (7)
[strallc:1096103] Failing at address: 0x7f6b01748120
[strallc:1096103] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6b07042520]
[strallc:1096103] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6b01748120]
[strallc:1096103] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6b016c8c1a]
[strallc:1096103] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6b017683e3]
[strallc:1096103] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6b01464a13]
[strallc:1096103] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6b01520ce5]
[strallc:1096103] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6b01af02c3]
[strallc:1096103] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6b01af97f9]
[strallc:1096103] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6b01a9a628]
[strallc:1096103] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6b01a9dc2d]
[strallc:1096103] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6b01a9dea9]
[strallc:1096103] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6b0884ed23]
[strallc:1096103] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6b088d048f]
[strallc:1096103] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6b088dfd75]
[strallc:1096103] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6b11215da5]
[strallc:1096103] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6b11216285]
[strallc:1096103] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b0dc5c7ca8]
[strallc:1096103] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6b089e01cb]
[strallc:1096103] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6b089e6183]
[strallc:1096103] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6b089e8093]
[strallc:1096103] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6b089e8c57]
[strallc:1096103] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55b0dc5bee1f]
[strallc:1096103] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6b07029d90]
[strallc:1096103] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6b07029e40]
[strallc:1096103] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55b0dc5bef15]
[strallc:1096103] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 28 03:51 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.72e-06)

Running unit tests ...

[strallc:1096110] *** Process received signal ***
[strallc:1096110] Signal: Floating point exception (8)
[strallc:1096110] Signal code: Invalid floating point operation (7)
[strallc:1096110] Failing at address: 0x7f1787f48120
[strallc:1096110] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f178d842520]
[strallc:1096110] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1787f48120]
[strallc:1096110] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1787ec8c1a]
[strallc:1096110] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1787f683e3]
[strallc:1096110] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1787c64a13]
[strallc:1096110] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1787d20ce5]
[strallc:1096110] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f17882f02c3]
[strallc:1096110] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f17882f97f9]
[strallc:1096110] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f178829a628]
[strallc:1096110] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f178829dc2d]
[strallc:1096110] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f178829dea9]
[strallc:1096110] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f178e396d23]
[strallc:1096110] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f178f02148f]
[strallc:1096110] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f178f030d75]
[strallc:1096110] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f17979fcda5]
[strallc:1096110] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f17979fd285]
[strallc:1096110] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b8950c380f]
[strallc:1096110] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f178f1511cb]
[strallc:1096110] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f178f157183]
[strallc:1096110] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f178f159093]
[strallc:1096110] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f178f159c57]
[strallc:1096110] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b8950bfd5f]
[strallc:1096110] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f178d829d90]
[strallc:1096110] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f178d829e40]
[strallc:1096110] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b8950bfe55]
[strallc:1096110] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 28 03:51 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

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
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00897 sec)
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
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.00535 sec)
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
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000053 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000021 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000019 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000021 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000021 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000053 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000053 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.572812e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.72146758e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     1.72128978e-12
1.00000000e-03     8.76490047e+00     8.76490047e+00     9.12159237e-12
1.00000000e-04     8.76490047e+00     8.76490047e+00     9.03543906e-11
1.00000000e-05     8.76490047e+00     8.76490046e+00     1.62986424e-09
1.00000000e-06     8.76490047e+00     8.76490048e+00     1.40612890e-08
TachoSolver: Release
====================
[Passed] (0.0259 sec)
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
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.549468e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.503563e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.915009e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.510462e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.245823e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.603116e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.816955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.871707e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000042 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.714559e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     7.41184891e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     8.74855743e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     1.14437348e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.54793511e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.57567381e-09
1.00000000e-06     2.24863477e+00     2.24863478e+00     1.20709824e-08
TachoSolver: Release
====================
[Passed] (0.019 sec)

Total Time: 0.0674 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 28 03:51 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.87e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.77e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.95e-05 sec)
[strallc:1096124] *** Process received signal ***
[strallc:1096124] Signal: Floating point exception (8)
[strallc:1096124] Signal code: Invalid floating point operation (7)
[strallc:1096124] Failing at address: 0x7f8f86d48120
[strallc:1096124] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8f8c042520]
[strallc:1096124] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8f86d48120]
[strallc:1096124] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8f86cc8c1a]
[strallc:1096124] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8f86d683e3]
[strallc:1096124] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8f86a64a13]
[strallc:1096124] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8f86b20ce5]
[strallc:1096124] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8f870f02c3]
[strallc:1096124] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8f870f97f9]
[strallc:1096124] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8f8709a628]
[strallc:1096124] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8f8709dc2d]
[strallc:1096124] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8f8709dea9]
[strallc:1096124] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8f8c796d23]
[strallc:1096124] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8f8d12048f]
[strallc:1096124] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8f8d12fd75]
[strallc:1096124] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8f95a72da5]
[strallc:1096124] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8f95a73285]
[strallc:1096124] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x564f3a35c74b]
[strallc:1096124] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8f959181cb]
[strallc:1096124] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8f9591e183]
[strallc:1096124] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8f95920093]
[strallc:1096124] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8f95920c57]
[strallc:1096124] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x564f3a34c29f]
[strallc:1096124] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8f8c029d90]
[strallc:1096124] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8f8c029e40]
[strallc:1096124] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x564f3a34c395]
[strallc:1096124] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 28 03:51 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.33e-06)

Running unit tests ...

[strallc:1096131] *** Process received signal ***
[strallc:1096131] Signal: Floating point exception (8)
[strallc:1096131] Signal code: Invalid floating point operation (7)
[strallc:1096131] Failing at address: 0x7f99e1348120
[strallc:1096131] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f99e6642520]
[strallc:1096131] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f99e1348120]
[strallc:1096131] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f99e12c8c1a]
[strallc:1096131] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f99e13683e3]
[strallc:1096131] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f99e1064a13]
[strallc:1096131] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f99e1120ce5]
[strallc:1096131] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f99e16f02c3]
[strallc:1096131] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f99e16f97f9]
[strallc:1096131] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f99e169a628]
[strallc:1096131] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f99e169dc2d]
[strallc:1096131] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f99e169dea9]
[strallc:1096131] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f99e6cafd23]
[strallc:1096131] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f99e773948f]
[strallc:1096131] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f99e7748d75]
[strallc:1096131] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f99effd1da5]
[strallc:1096131] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f99effd2285]
[strallc:1096131] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56258672a888]
[strallc:1096131] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f99e77e01cb]
[strallc:1096131] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f99e77e6183]
[strallc:1096131] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f99e77e8093]
[strallc:1096131] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f99e77e8c57]
[strallc:1096131] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x56258670caef]
[strallc:1096131] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f99e6629d90]
[strallc:1096131] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f99e6629e40]
[strallc:1096131] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x56258670cbe5]
[strallc:1096131] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 28 03:51 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

[strallc:1096138] *** Process received signal ***
[strallc:1096138] Signal: Floating point exception (8)
[strallc:1096138] Signal code: Invalid floating point operation (7)
[strallc:1096138] Failing at address: 0x7f7be1348120
[strallc:1096138] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7be6c42520]
[strallc:1096138] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7be1348120]
[strallc:1096138] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7be12c8c1a]
[strallc:1096138] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7be13683e3]
[strallc:1096138] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7be1064a13]
[strallc:1096138] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ccg7mtvunqbvh444sy7hvuepzsv6iukc/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7be1120ce5]
[strallc:1096138] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7be16f02c3]
[strallc:1096138] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7be16f97f9]
[strallc:1096138] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7be169a628]
[strallc:1096138] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7be169dc2d]
[strallc:1096138] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gyvxutrhtu3s3n42z7yst2dev27qhi4a/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7be169dea9]
[strallc:1096138] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7be845bd23]
[strallc:1096138] [12] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7be84d048f]
[strallc:1096138] [13] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7be84dfd75]
[strallc:1096138] [14] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7bf0e25da5]
[strallc:1096138] [15] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7bf0e26285]
[strallc:1096138] [16] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55fe584d1033]
[strallc:1096138] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7be85e01cb]
[strallc:1096138] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7be85e6183]
[strallc:1096138] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7be85e8093]
[strallc:1096138] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-sz6ae7pai2pxc3fp57p3xpjdhsrbemf7/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7be85e8c57]
[strallc:1096138] [21] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55fe584c8bef]
[strallc:1096138] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7be6c29d90]
[strallc:1096138] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7be6c29e40]
[strallc:1096138] [24] /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55fe584c8ce5]
[strallc:1096138] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 28 03:51 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runTachoSolverUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.28e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.7605e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.2382e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000084 s

ExternalInterface:: factorize time 0.000109382
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000315975
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000003 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000004 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000254042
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

ExternalInterface:: analyze time 1.6004e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 4.335e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000050 s

ExternalInterface:: factorize time 6.9993e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.000245334
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000012 s

results after refactoring (numeric only) matrix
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.000240706
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00158 sec)

Total Time: 0.00167 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 28 03:51 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests
"runMeshMapUnitTests" start time: Nov 28 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.31e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0147 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00663 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00113 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00531 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.15e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.97e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00357 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0034 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00326 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00125 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00378 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00345 sec)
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
        = rel_err(1, 1) = 2.22045e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00133 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00373 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.212 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.16 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.46 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[49354,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.72 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 28 03:52 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-ddkjiqn/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 28 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.9e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (5e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000123 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (4e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (4.3e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.8e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.2e-05 sec)

Total Time: 0.000765 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 28 03:52 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 28 03:52 MST
