Start testing: Nov 27 04:52 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.23e-06)

Running unit tests ...

[strallc:3357756] *** Process received signal ***
[strallc:3357756] Signal: Floating point exception (8)
[strallc:3357756] Signal code: Invalid floating point operation (7)
[strallc:3357756] Failing at address: 0x7fbaceb48120
[strallc:3357756] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbad5642520]
[strallc:3357756] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbaceb48120]
[strallc:3357756] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbaceac8c1a]
[strallc:3357756] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbaceb683e3]
[strallc:3357756] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbace864a13]
[strallc:3357756] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbace920ce5]
[strallc:3357756] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbad06f12c3]
[strallc:3357756] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbad06fa7f9]
[strallc:3357756] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbad069b628]
[strallc:3357756] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbad069ec2d]
[strallc:3357756] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbad069eea9]
[strallc:3357756] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbad671ad23]
[strallc:3357756] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbad679b48f]
[strallc:3357756] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbad67aad75]
[strallc:3357756] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbadf1bfda5]
[strallc:3357756] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbadf1c0285]
[strallc:3357756] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMathHelpersUnitTests(+0x67796)[0x55d754c27796]
[strallc:3357756] [17] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55d754c291ad]
[strallc:3357756] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbadf18c1cb]
[strallc:3357756] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbadf192183]
[strallc:3357756] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbadf194093]
[strallc:3357756] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbadf194c57]
[strallc:3357756] [22] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55d754bffb7f]
[strallc:3357756] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbad5629d90]
[strallc:3357756] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbad5629e40]
[strallc:3357756] [25] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55d754bffc75]
[strallc:3357756] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.17 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Nov 27 04:52 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runBLASUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.69e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.54e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.67e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (8.45e-06 sec)
[strallc:3357762] *** Process received signal ***
[strallc:3357762] Signal: Floating point exception (8)
[strallc:3357762] Signal code: Invalid floating point operation (7)
[strallc:3357762] Failing at address: 0x7ff47e548120
[strallc:3357762] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff48dc42520]
[strallc:3357762] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff47e548120]
[strallc:3357762] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff47e4c8c1a]
[strallc:3357762] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff47e5683e3]
[strallc:3357762] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff47e264a13]
[strallc:3357762] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff47e320ce5]
[strallc:3357762] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff47f0f12c3]
[strallc:3357762] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff47f0fa7f9]
[strallc:3357762] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff47f09b628]
[strallc:3357762] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff47f09ec2d]
[strallc:3357762] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff47f09eea9]
[strallc:3357762] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff48e24ed23]
[strallc:3357762] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff48e74048f]
[strallc:3357762] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff48e74fd75]
[strallc:3357762] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff48eed3da5]
[strallc:3357762] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff48eed4285]
[strallc:3357762] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x558ca9a48ca8]
[strallc:3357762] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff48eea21cb]
[strallc:3357762] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff48eea8183]
[strallc:3357762] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff48eeaa093]
[strallc:3357762] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff48eeaac57]
[strallc:3357762] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BLASUnitTests(main+0x4f)[0x558ca9a469af]
[strallc:3357762] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff48dc29d90]
[strallc:3357762] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff48dc29e40]
[strallc:3357762] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BLASUnitTests(_start+0x25)[0x558ca9a46aa5]
[strallc:3357762] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 27 04:52 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElectroThermalUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

[strallc:3357768] *** Process received signal ***
[strallc:3357768] Signal: Floating point exception (8)
[strallc:3357768] Signal code: Invalid floating point operation (7)
[strallc:3357768] Failing at address: 0x7ff4a6148120
[strallc:3357768] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff4acc42520]
[strallc:3357768] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff4a6148120]
[strallc:3357768] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4a60c8c1a]
[strallc:3357768] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4a61683e3]
[strallc:3357768] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff4a5e64a13]
[strallc:3357768] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff4a5f20ce5]
[strallc:3357768] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff4a7cf12c3]
[strallc:3357768] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff4a7cfa7f9]
[strallc:3357768] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff4a7c9b628]
[strallc:3357768] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff4a7c9ec2d]
[strallc:3357768] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff4a7c9eea9]
[strallc:3357768] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff4ad2afd23]
[strallc:3357768] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff4add5848f]
[strallc:3357768] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff4add67d75]
[strallc:3357768] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff4b6603da5]
[strallc:3357768] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff4b6604285]
[strallc:3357768] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55ccef7b3712]
[strallc:3357768] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff4adde01cb]
[strallc:3357768] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff4adde6183]
[strallc:3357768] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff4adde8093]
[strallc:3357768] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff4adde8c57]
[strallc:3357768] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55ccef7b144f]
[strallc:3357768] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff4acc29d90]
[strallc:3357768] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff4acc29e40]
[strallc:3357768] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55ccef7b1545]
[strallc:3357768] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 27 04:52 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.27e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000306 sec)
[strallc:3357774] *** Process received signal ***
[strallc:3357774] Signal: Floating point exception (8)
[strallc:3357774] Signal code: Invalid floating point operation (7)
[strallc:3357774] Failing at address: 0x7f18d6948120
[strallc:3357774] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f18dd442520]
[strallc:3357774] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f18d6948120]
[strallc:3357774] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f18d68c8c1a]
[strallc:3357774] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f18d69683e3]
[strallc:3357774] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f18d6664a13]
[strallc:3357774] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f18d6720ce5]
[strallc:3357774] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f18d84f12c3]
[strallc:3357774] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f18d84fa7f9]
[strallc:3357774] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f18d849b628]
[strallc:3357774] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f18d849ec2d]
[strallc:3357774] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f18d849eea9]
[strallc:3357774] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f18ddb8ad23]
[strallc:3357774] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f18de50148f]
[strallc:3357774] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f18de510d75]
[strallc:3357774] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f18e6e3dda5]
[strallc:3357774] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f18e6e3e285]
[strallc:3357774] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55a013f43d6e]
[strallc:3357774] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f18e6ce31cb]
[strallc:3357774] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f18e6ce9183]
[strallc:3357774] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f18e6ceb093]
[strallc:3357774] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f18e6cebc57]
[strallc:3357774] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55a013f3f8df]
[strallc:3357774] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f18dd429d90]
[strallc:3357774] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f18dd429e40]
[strallc:3357774] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55a013f3f9d5]
[strallc:3357774] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 27 04:52 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.85e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000123 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (8.63e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.11e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.62e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.7e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.74e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.83e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.78e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.09e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.11e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000135 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.19e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.77e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.53e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.69e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.68e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.32e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (4.73e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.32e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.23e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.19e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.18e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.16e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.16e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.17e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.17e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.16e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.15e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.14e-05 sec)

Total Time: 0.00166 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 27 04:52 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.33e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000177 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.16e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000138 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00139 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000153 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00156 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000139 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000357 sec)

Total Time: 0.00407 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 27 04:52 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runMaterialBasisUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000343 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000103 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (9.43e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000107 sec)

Total Time: 0.00076 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 27 04:52 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runReadDataUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.69e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.42e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.1e-05 sec)
[strallc:3357798] *** Process received signal ***
[strallc:3357798] Signal: Floating point exception (8)
[strallc:3357798] Signal code: Invalid floating point operation (7)
[strallc:3357798] Failing at address: 0x7fd46a948120
[strallc:3357798] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd471442520]
[strallc:3357798] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd46a948120]
[strallc:3357798] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd46a8c8c1a]
[strallc:3357798] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd46a9683e3]
[strallc:3357798] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd46a664a13]
[strallc:3357798] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd46a720ce5]
[strallc:3357798] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd46c4f12c3]
[strallc:3357798] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd46c4fa7f9]
[strallc:3357798] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd46c49b628]
[strallc:3357798] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd46c49ec2d]
[strallc:3357798] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd46c49eea9]
[strallc:3357798] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd471f96d23]
[strallc:3357798] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd47acad48f]
[strallc:3357798] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd47acbcd75]
[strallc:3357798] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd47ae34da5]
[strallc:3357798] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd47ae35285]
[strallc:3357798] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x561914cfb927]
[strallc:3357798] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd47ae011cb]
[strallc:3357798] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd47ae07183]
[strallc:3357798] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd47ae09093]
[strallc:3357798] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd47ae09c57]
[strallc:3357798] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ReadDataUnitTests(main+0x4f)[0x561914cf757f]
[strallc:3357798] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd471429d90]
[strallc:3357798] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd471429e40]
[strallc:3357798] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ReadDataUnitTests(_start+0x25)[0x561914cf7675]
[strallc:3357798] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 27 04:52 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

[strallc:3357804] *** Process received signal ***
[strallc:3357804] Signal: Floating point exception (8)
[strallc:3357804] Signal code: Invalid floating point operation (7)
[strallc:3357804] Failing at address: 0x7fc6e5748120
[strallc:3357804] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc6ec242520]
[strallc:3357804] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc6e5748120]
[strallc:3357804] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc6e56c8c1a]
[strallc:3357804] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc6e57683e3]
[strallc:3357804] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc6e5464a13]
[strallc:3357804] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc6e5520ce5]
[strallc:3357804] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc6e72f12c3]
[strallc:3357804] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc6e72fa7f9]
[strallc:3357804] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc6e729b628]
[strallc:3357804] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc6e729ec2d]
[strallc:3357804] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc6e729eea9]
[strallc:3357804] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc6ecd96d23]
[strallc:3357804] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc6f5cc348f]
[strallc:3357804] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc6f5cd2d75]
[strallc:3357804] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc6f5da2da5]
[strallc:3357804] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc6f5da3285]
[strallc:3357804] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x561e9b616b82]
[strallc:3357804] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc6f5d6f1cb]
[strallc:3357804] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc6f5d75183]
[strallc:3357804] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc6f5d77093]
[strallc:3357804] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc6f5d77c57]
[strallc:3357804] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x561e9b6143df]
[strallc:3357804] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc6ec229d90]
[strallc:3357804] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc6ec229e40]
[strallc:3357804] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x561e9b6144d5]
[strallc:3357804] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 27 04:52 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElementUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.74e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.98e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.02e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.29e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.52e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.45e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.74e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.33e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.46e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.58e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.36e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.08e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000191 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000221 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.26e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.64e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.66e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.83e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000168 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.19e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.81e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.37e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.23e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.62e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.88e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.57e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.53e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.76e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.11e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.99e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.4e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.68e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.38e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.1e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.43e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.75e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.11e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.69e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.3e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.09e-05 sec)
[strallc:3357810] *** Process received signal ***
[strallc:3357810] Signal: Floating point exception (8)
[strallc:3357810] Signal code: Invalid floating point operation (7)
[strallc:3357810] Failing at address: 0x7f963c948120
[strallc:3357810] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f964c242520]
[strallc:3357810] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f963c948120]
[strallc:3357810] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f963c8c8c1a]
[strallc:3357810] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f963c9683e3]
[strallc:3357810] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f963c664a13]
[strallc:3357810] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f963c720ce5]
[strallc:3357810] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f963e0f12c3]
[strallc:3357810] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f963e0fa7f9]
[strallc:3357810] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f963e09b628]
[strallc:3357810] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f963e09ec2d]
[strallc:3357810] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f963e09eea9]
[strallc:3357810] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f964c492d23]
[strallc:3357810] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f964c9c848f]
[strallc:3357810] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f964c9d7d75]
[strallc:3357810] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f964d089da5]
[strallc:3357810] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f964d08a285]
[strallc:3357810] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d871e129a8]
[strallc:3357810] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f964cf311cb]
[strallc:3357810] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f964cf37183]
[strallc:3357810] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f964cf39093]
[strallc:3357810] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f964cf39c57]
[strallc:3357810] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElementUnitTests(main+0x4f)[0x55d871de8e9f]
[strallc:3357810] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f964c229d90]
[strallc:3357810] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f964c229e40]
[strallc:3357810] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElementUnitTests(_start+0x25)[0x55d871de8f95]
[strallc:3357810] *** End of error message ***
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
"runElementUnitTests" end time: Nov 27 04:52 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.66e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000442 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000107 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.14e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.06e-05 sec)

Total Time: 0.000722 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 27 04:52 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runTensorNormUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000231 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (7.51e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (5.83e-05 sec)

Total Time: 0.000458 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 27 04:52 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.82e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.13e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.02e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.27e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.27e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.95e-06 sec)

Total Time: 0.000111 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 27 04:52 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runThermostaticUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000166 sec)
[strallc:3357834] *** Process received signal ***
[strallc:3357834] Signal: Floating point exception (8)
[strallc:3357834] Signal code: Invalid floating point operation (7)
[strallc:3357834] Failing at address: 0x7f4080948120
[strallc:3357834] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4087442520]
[strallc:3357834] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4080948120]
[strallc:3357834] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f40808c8c1a]
[strallc:3357834] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f40809683e3]
[strallc:3357834] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4080664a13]
[strallc:3357834] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4080720ce5]
[strallc:3357834] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f40824f12c3]
[strallc:3357834] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f40824fa7f9]
[strallc:3357834] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f408249b628]
[strallc:3357834] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f408249ec2d]
[strallc:3357834] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f408249eea9]
[strallc:3357834] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4087b85d23]
[strallc:3357834] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f408850148f]
[strallc:3357834] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4088510d75]
[strallc:3357834] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4090e39da5]
[strallc:3357834] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4090e3a285]
[strallc:3357834] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55586891fc78]
[strallc:3357834] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4090cdf1cb]
[strallc:3357834] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4090ce5183]
[strallc:3357834] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4090ce7093]
[strallc:3357834] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4090ce7c57]
[strallc:3357834] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55586890f1ef]
[strallc:3357834] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4087429d90]
[strallc:3357834] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4087429e40]
[strallc:3357834] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55586890f2e5]
[strallc:3357834] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 27 04:52 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElastostaticUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.57e-06)

Running unit tests ...

[strallc:3357840] *** Process received signal ***
[strallc:3357840] Signal: Floating point exception (8)
[strallc:3357840] Signal code: Invalid floating point operation (7)
[strallc:3357840] Failing at address: 0x7f75d8b48120
[strallc:3357840] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f75df642520]
[strallc:3357840] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f75d8b48120]
[strallc:3357840] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f75d8ac8c1a]
[strallc:3357840] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f75d8b683e3]
[strallc:3357840] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f75d8864a13]
[strallc:3357840] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f75d8920ce5]
[strallc:3357840] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f75da6f12c3]
[strallc:3357840] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f75da6fa7f9]
[strallc:3357840] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f75da69b628]
[strallc:3357840] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f75da69ec2d]
[strallc:3357840] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f75da69eea9]
[strallc:3357840] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f75dfd96d23]
[strallc:3357840] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f75e070148f]
[strallc:3357840] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f75e0710d75]
[strallc:3357840] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f75e904eda5]
[strallc:3357840] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f75e904f285]
[strallc:3357840] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55dbe9a55323]
[strallc:3357840] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f75e8ef41cb]
[strallc:3357840] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f75e8efa183]
[strallc:3357840] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f75e8efc093]
[strallc:3357840] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f75e8efcc57]
[strallc:3357840] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55dbe9a4511f]
[strallc:3357840] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f75df629d90]
[strallc:3357840] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f75df629e40]
[strallc:3357840] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55dbe9a45215]
[strallc:3357840] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 27 04:52 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.08e-06)

Running unit tests ...

[strallc:3357846] *** Process received signal ***
[strallc:3357846] Signal: Floating point exception (8)
[strallc:3357846] Signal code: Invalid floating point operation (7)
[strallc:3357846] Failing at address: 0x7f8308348120
[strallc:3357846] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f830ee42520]
[strallc:3357846] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8308348120]
[strallc:3357846] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f83082c8c1a]
[strallc:3357846] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f83083683e3]
[strallc:3357846] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8308064a13]
[strallc:3357846] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8308120ce5]
[strallc:3357846] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8309ef12c3]
[strallc:3357846] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8309efa7f9]
[strallc:3357846] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8309e9b628]
[strallc:3357846] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8309e9ec2d]
[strallc:3357846] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8309e9eea9]
[strallc:3357846] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f830f596d23]
[strallc:3357846] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f830ff6a48f]
[strallc:3357846] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f830ff79d75]
[strallc:3357846] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f83188b7da5]
[strallc:3357846] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f83188b8285]
[strallc:3357846] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5624677b7273]
[strallc:3357846] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f83100b91cb]
[strallc:3357846] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f83100bf183]
[strallc:3357846] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f83100c1093]
[strallc:3357846] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f83100c1c57]
[strallc:3357846] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5624677a295f]
[strallc:3357846] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f830ee29d90]
[strallc:3357846] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f830ee29e40]
[strallc:3357846] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5624677a2a55]
[strallc:3357846] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 27 04:52 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runThermoelasticUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.97e-06)

Running unit tests ...

[strallc:3357852] *** Process received signal ***
[strallc:3357852] Signal: Floating point exception (8)
[strallc:3357852] Signal code: Invalid floating point operation (7)
[strallc:3357852] Failing at address: 0x7f24b3b48120
[strallc:3357852] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f24ba642520]
[strallc:3357852] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f24b3b48120]
[strallc:3357852] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f24b3ac8c1a]
[strallc:3357852] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f24b3b683e3]
[strallc:3357852] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f24b3864a13]
[strallc:3357852] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f24b3920ce5]
[strallc:3357852] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f24b56f12c3]
[strallc:3357852] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f24b56fa7f9]
[strallc:3357852] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f24b569b628]
[strallc:3357852] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f24b569ec2d]
[strallc:3357852] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f24b569eea9]
[strallc:3357852] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f24bad96d23]
[strallc:3357852] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f24bb76a48f]
[strallc:3357852] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f24bb779d75]
[strallc:3357852] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f24c40a1540]
[strallc:3357852] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55b5ad857c89]
[strallc:3357852] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f24bb8b91cb]
[strallc:3357852] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f24bb8bf183]
[strallc:3357852] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f24bb8c1093]
[strallc:3357852] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f24bb8c1c57]
[strallc:3357852] [20] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55b5ad85490f]
[strallc:3357852] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f24ba629d90]
[strallc:3357852] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f24ba629e40]
[strallc:3357852] [23] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55b5ad854a05]
[strallc:3357852] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 27 04:52 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runAugLagStressUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.49e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.84e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.17e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.87e-05 sec)
[strallc:3357858] *** Process received signal ***
[strallc:3357858] Signal: Floating point exception (8)
[strallc:3357858] Signal code: Invalid floating point operation (7)
[strallc:3357858] Failing at address: 0x7fa632548120
[strallc:3357858] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa638c42520]
[strallc:3357858] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa632548120]
[strallc:3357858] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa6324c8c1a]
[strallc:3357858] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa6325683e3]
[strallc:3357858] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa632264a13]
[strallc:3357858] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa632320ce5]
[strallc:3357858] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa6336f12c3]
[strallc:3357858] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa6336fa7f9]
[strallc:3357858] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa63369b628]
[strallc:3357858] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa63369ec2d]
[strallc:3357858] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa63369eea9]
[strallc:3357858] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa639396d23]
[strallc:3357858] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa639d4048f]
[strallc:3357858] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa639d4fd75]
[strallc:3357858] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa642ca9da5]
[strallc:3357858] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa642caa285]
[strallc:3357858] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e0206a0138]
[strallc:3357858] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa63a4b91cb]
[strallc:3357858] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa63a4bf183]
[strallc:3357858] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa63a4c1093]
[strallc:3357858] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa63a4c1c57]
[strallc:3357858] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55e02069679f]
[strallc:3357858] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa638c29d90]
[strallc:3357858] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa638c29e40]
[strallc:3357858] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55e020696895]
[strallc:3357858] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 27 04:52 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElectrostaticsUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

[strallc:3357864] *** Process received signal ***
[strallc:3357864] Signal: Floating point exception (8)
[strallc:3357864] Signal code: Invalid floating point operation (7)
[strallc:3357864] Failing at address: 0x7f308fb48120
[strallc:3357864] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3096642520]
[strallc:3357864] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f308fb48120]
[strallc:3357864] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f308fac8c1a]
[strallc:3357864] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f308fb683e3]
[strallc:3357864] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f308f864a13]
[strallc:3357864] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f308f920ce5]
[strallc:3357864] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f30916f12c3]
[strallc:3357864] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f30916fa7f9]
[strallc:3357864] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f309169b628]
[strallc:3357864] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f309169ec2d]
[strallc:3357864] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f309169eea9]
[strallc:3357864] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3097196d23]
[strallc:3357864] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f30a00c048f]
[strallc:3357864] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f30a00cfd75]
[strallc:3357864] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f30a019fda5]
[strallc:3357864] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f30a01a0285]
[strallc:3357864] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d280b7d748]
[strallc:3357864] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f30a016c1cb]
[strallc:3357864] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f30a0172183]
[strallc:3357864] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f30a0174093]
[strallc:3357864] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f30a0174c57]
[strallc:3357864] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55d280b7890f]
[strallc:3357864] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3096629d90]
[strallc:3357864] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3096629e40]
[strallc:3357864] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55d280b78a05]
[strallc:3357864] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 27 04:52 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElectroelasticUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-06)

Running unit tests ...

[strallc:3357870] *** Process received signal ***
[strallc:3357870] Signal: Floating point exception (8)
[strallc:3357870] Signal code: Invalid floating point operation (7)
[strallc:3357870] Failing at address: 0x7f35e5748120
[strallc:3357870] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f35ec242520]
[strallc:3357870] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f35e5748120]
[strallc:3357870] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f35e56c8c1a]
[strallc:3357870] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f35e57683e3]
[strallc:3357870] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f35e5464a13]
[strallc:3357870] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f35e5520ce5]
[strallc:3357870] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f35e72f12c3]
[strallc:3357870] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f35e72fa7f9]
[strallc:3357870] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f35e729b628]
[strallc:3357870] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f35e729ec2d]
[strallc:3357870] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f35e729eea9]
[strallc:3357870] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f35ecd96d23]
[strallc:3357870] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f35ed31248f]
[strallc:3357870] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f35ed321d75]
[strallc:3357870] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f35f5d42da5]
[strallc:3357870] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f35f5d43285]
[strallc:3357870] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x556635a2ded3]
[strallc:3357870] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f35f5d0f1cb]
[strallc:3357870] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f35f5d15183]
[strallc:3357870] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f35f5d17093]
[strallc:3357870] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f35f5d17c57]
[strallc:3357870] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x556635a2bf5f]
[strallc:3357870] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f35ec229d90]
[strallc:3357870] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f35ec229e40]
[strallc:3357870] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x556635a2c055]
[strallc:3357870] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 27 04:52 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.74e-06)

Running unit tests ...

[strallc:3357876] *** Process received signal ***
[strallc:3357876] Signal: Floating point exception (8)
[strallc:3357876] Signal code: Invalid floating point operation (7)
[strallc:3357876] Failing at address: 0x7f1231748120
[strallc:3357876] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1238242520]
[strallc:3357876] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1231748120]
[strallc:3357876] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12316c8c1a]
[strallc:3357876] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12317683e3]
[strallc:3357876] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1231464a13]
[strallc:3357876] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1231520ce5]
[strallc:3357876] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12332f12c3]
[strallc:3357876] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12332fa7f9]
[strallc:3357876] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f123329b628]
[strallc:3357876] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f123329ec2d]
[strallc:3357876] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f123329eea9]
[strallc:3357876] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f12388afd23]
[strallc:3357876] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f123933948f]
[strallc:3357876] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1239348d75]
[strallc:3357876] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f1241bd6540]
[strallc:3357876] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55a93de0b562]
[strallc:3357876] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f12393e01cb]
[strallc:3357876] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f12393e6183]
[strallc:3357876] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f12393e8093]
[strallc:3357876] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f12393e8c57]
[strallc:3357876] [20] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55a93de0984f]
[strallc:3357876] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1238229d90]
[strallc:3357876] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1238229e40]
[strallc:3357876] [23] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55a93de09945]
[strallc:3357876] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 27 04:52 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.54e-06)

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
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000039 s

TachoSolver: Release
====================
[Passed] (0.000579 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000172 sec)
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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000010 s

TachoSolver: Release
====================
[Passed] (0.000292 sec)
[strallc:3357882] *** Process received signal ***
[strallc:3357882] Signal: Floating point exception (8)
[strallc:3357882] Signal code: Invalid floating point operation (7)
[strallc:3357882] Failing at address: 0x7fa89ff48120
[strallc:3357882] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa8a6242520]
[strallc:3357882] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa89ff48120]
[strallc:3357882] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa89fec8c1a]
[strallc:3357882] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa89ff683e3]
[strallc:3357882] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa89fc64a13]
[strallc:3357882] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa89fd20ce5]
[strallc:3357882] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa8a10f12c3]
[strallc:3357882] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa8a10fa7f9]
[strallc:3357882] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa8a109b628]
[strallc:3357882] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa8a109ec2d]
[strallc:3357882] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa8a109eea9]
[strallc:3357882] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa8a6996d23]
[strallc:3357882] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa8a731a48f]
[strallc:3357882] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa8a7329d75]
[strallc:3357882] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa8b08abda5]
[strallc:3357882] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa8b08ac285]
[strallc:3357882] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x557f1da11b56]
[strallc:3357882] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa8a742a1cb]
[strallc:3357882] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa8a7430183]
[strallc:3357882] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa8a7432093]
[strallc:3357882] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa8a7432c57]
[strallc:3357882] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x557f1da03fff]
[strallc:3357882] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa8a6229d90]
[strallc:3357882] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa8a6229e40]
[strallc:3357882] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x557f1da040f5]
[strallc:3357882] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 27 04:52 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000219 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.61e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000116 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.96e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.8e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.45e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.35e-05 sec)
[strallc:3357888] *** Process received signal ***
[strallc:3357888] Signal: Floating point exception (8)
[strallc:3357888] Signal code: Invalid floating point operation (7)
[strallc:3357888] Failing at address: 0x7f8f39148120
[strallc:3357888] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8f3f842520]
[strallc:3357888] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8f39148120]
[strallc:3357888] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8f390c8c1a]
[strallc:3357888] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8f391683e3]
[strallc:3357888] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8f38e64a13]
[strallc:3357888] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8f38f20ce5]
[strallc:3357888] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8f3a2f12c3]
[strallc:3357888] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8f3a2fa7f9]
[strallc:3357888] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8f3a29b628]
[strallc:3357888] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8f3a29ec2d]
[strallc:3357888] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8f3a29eea9]
[strallc:3357888] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8f41027d23]
[strallc:3357888] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8f410ad48f]
[strallc:3357888] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8f410bcd75]
[strallc:3357888] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8f499e4da5]
[strallc:3357888] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8f499e5285]
[strallc:3357888] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564713bfdca8]
[strallc:3357888] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8f411e01cb]
[strallc:3357888] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8f411e6183]
[strallc:3357888] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8f411e8093]
[strallc:3357888] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8f411e8c57]
[strallc:3357888] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x564713bf4e1f]
[strallc:3357888] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8f3f829d90]
[strallc:3357888] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8f3f829e40]
[strallc:3357888] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x564713bf4f15]
[strallc:3357888] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 27 04:52 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 27 04:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:3357894] *** Process received signal ***
[strallc:3357894] Signal: Floating point exception (8)
[strallc:3357894] Signal code: Invalid floating point operation (7)
[strallc:3357894] Failing at address: 0x7fe066f48120
[strallc:3357894] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe06d642520]
[strallc:3357894] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe066f48120]
[strallc:3357894] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe066ec8c1a]
[strallc:3357894] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe066f683e3]
[strallc:3357894] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe066c64a13]
[strallc:3357894] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe066d20ce5]
[strallc:3357894] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe0680f12c3]
[strallc:3357894] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe0680fa7f9]
[strallc:3357894] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe06809b628]
[strallc:3357894] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe06809ec2d]
[strallc:3357894] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe06809eea9]
[strallc:3357894] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe06dd96d23]
[strallc:3357894] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe06e74048f]
[strallc:3357894] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe06e74fd75]
[strallc:3357894] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe077730da5]
[strallc:3357894] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe077731285]
[strallc:3357894] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55e02464480f]
[strallc:3357894] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe06eeb91cb]
[strallc:3357894] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe06eebf183]
[strallc:3357894] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe06eec1093]
[strallc:3357894] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe06eec1c57]
[strallc:3357894] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55e024640d5f]
[strallc:3357894] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe06d629d90]
[strallc:3357894] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe06d629e40]
[strallc:3357894] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55e024640e55]
[strallc:3357894] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 27 04:53 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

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
             time for copying A into supernodes:                0.000041 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000015 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

TachoSolver: Release
====================
[Passed] (0.00896 sec)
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
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000009 s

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
[Passed] (0.00543 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000020 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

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

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000043 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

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
[Passed] (0.0266 sec)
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
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.0039 sec)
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
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000008 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00393 sec)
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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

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

Total Time: 0.068 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 27 04:53 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.51e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.25e-05 sec)
[strallc:3357906] *** Process received signal ***
[strallc:3357906] Signal: Floating point exception (8)
[strallc:3357906] Signal code: Invalid floating point operation (7)
[strallc:3357906] Failing at address: 0x7f0973948120
[strallc:3357906] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f097a442520]
[strallc:3357906] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0973948120]
[strallc:3357906] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f09738c8c1a]
[strallc:3357906] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f09739683e3]
[strallc:3357906] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0973664a13]
[strallc:3357906] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0973720ce5]
[strallc:3357906] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f09754f12c3]
[strallc:3357906] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f09754fa7f9]
[strallc:3357906] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f097549b628]
[strallc:3357906] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f097549ec2d]
[strallc:3357906] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f097549eea9]
[strallc:3357906] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f097af8ad23]
[strallc:3357906] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f097b50d48f]
[strallc:3357906] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f097b51cd75]
[strallc:3357906] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0983f2bda5]
[strallc:3357906] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0983f2c285]
[strallc:3357906] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55ab7386174b]
[strallc:3357906] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0983ef81cb]
[strallc:3357906] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0983efe183]
[strallc:3357906] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0983f00093]
[strallc:3357906] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0983f00c57]
[strallc:3357906] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55ab7385129f]
[strallc:3357906] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f097a429d90]
[strallc:3357906] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f097a429e40]
[strallc:3357906] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55ab73851395]
[strallc:3357906] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 27 04:53 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.22e-06)

Running unit tests ...

[strallc:3357912] *** Process received signal ***
[strallc:3357912] Signal: Floating point exception (8)
[strallc:3357912] Signal code: Invalid floating point operation (7)
[strallc:3357912] Failing at address: 0x7f9d18748120
[strallc:3357912] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9d1f242520]
[strallc:3357912] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9d18748120]
[strallc:3357912] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9d186c8c1a]
[strallc:3357912] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9d187683e3]
[strallc:3357912] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9d18464a13]
[strallc:3357912] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9d18520ce5]
[strallc:3357912] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9d1a2f12c3]
[strallc:3357912] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9d1a2fa7f9]
[strallc:3357912] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9d1a29b628]
[strallc:3357912] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9d1a29ec2d]
[strallc:3357912] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9d1a29eea9]
[strallc:3357912] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9d1fd73d23]
[strallc:3357912] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9d1fde848f]
[strallc:3357912] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9d1fdf7d75]
[strallc:3357912] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9d28d1bda5]
[strallc:3357912] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9d28d1c285]
[strallc:3357912] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557081865888]
[strallc:3357912] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9d28ce81cb]
[strallc:3357912] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9d28cee183]
[strallc:3357912] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9d28cf0093]
[strallc:3357912] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9d28cf0c57]
[strallc:3357912] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x557081847aef]
[strallc:3357912] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9d1f229d90]
[strallc:3357912] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9d1f229e40]
[strallc:3357912] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x557081847be5]
[strallc:3357912] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 27 04:53 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

[strallc:3357918] *** Process received signal ***
[strallc:3357918] Signal: Floating point exception (8)
[strallc:3357918] Signal code: Invalid floating point operation (7)
[strallc:3357918] Failing at address: 0x7efd40d48120
[strallc:3357918] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efd47442520]
[strallc:3357918] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efd40d48120]
[strallc:3357918] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efd40cc8c1a]
[strallc:3357918] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efd40d683e3]
[strallc:3357918] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efd40a64a13]
[strallc:3357918] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-zdziee3dxwlxipvbxvaga3ybx3iyl5po/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efd40b20ce5]
[strallc:3357918] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efd41ef12c3]
[strallc:3357918] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efd41efa7f9]
[strallc:3357918] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efd41e9b628]
[strallc:3357918] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efd41e9ec2d]
[strallc:3357918] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lkkznl3xi4gcfyv7oqdaradccmemavlk/lib/libnetcdf.so.19(nc__create+0x19)[0x7efd41e9eea9]
[strallc:3357918] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libexodus.so.14(ex_create_int+0x83)[0x7efd48596d23]
[strallc:3357918] [12] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efd48c5948f]
[strallc:3357918] [13] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efd48c68d75]
[strallc:3357918] [14] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efd5168eda5]
[strallc:3357918] [15] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efd5168f285]
[strallc:3357918] [16] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x56322b6c3033]
[strallc:3357918] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efd515341cb]
[strallc:3357918] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efd5153a183]
[strallc:3357918] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efd5153c093]
[strallc:3357918] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-p3d37j3ibtukqqq3breeh7zy4pkycxtn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efd5153cc57]
[strallc:3357918] [21] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x56322b6babef]
[strallc:3357918] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efd47429d90]
[strallc:3357918] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efd47429e40]
[strallc:3357918] [24] /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x56322b6bace5]
[strallc:3357918] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 27 04:53 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runTachoSolverUnitTests" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.16e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.6863e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.002e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000065 s

ExternalInterface:: factorize time 8.1175e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000041 s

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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000220994
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000002 s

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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000167616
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

ExternalInterface:: analyze time 9.359e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.477e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000040 s

ExternalInterface:: factorize time 5.5569e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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

tacho:: solve time (10) = 0.000179043
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000007 s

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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000204311
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00114 sec)

Total Time: 0.00122 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 27 04:53 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-deyakld5vz7suwcjeayjuzzqqjxiegs4/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests
"runMeshMapUnitTests" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.65e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0235 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00837 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00293 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00117 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00554 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (8.09e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.4e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00361 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00345 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00328 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 2.77556e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 [FAILED]  (0.00124 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00366 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00351 sec)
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
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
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
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 [FAILED]  (0.00129 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00355 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.03 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.33 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[17882,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.58 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 27 04:53 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-hxtncb4/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 27 04:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2.3e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.3e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.3e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.4e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.00014 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.7e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.9e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (4.2e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (5.2e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.5e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.2e-05 sec)

Total Time: 0.000751 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 27 04:53 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 27 04:53 MST
