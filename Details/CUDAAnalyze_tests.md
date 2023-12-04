Start testing: Dec 04 06:45 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.91e-06)

Running unit tests ...

[strallc:4138829] *** Process received signal ***
[strallc:4138829] Signal: Floating point exception (8)
[strallc:4138829] Signal code: Invalid floating point operation (7)
[strallc:4138829] Failing at address: 0x7f5b05348120
[strallc:4138829] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5b6d242520]
[strallc:4138829] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5b05348120]
[strallc:4138829] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5b052c8c1a]
[strallc:4138829] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5b053683e3]
[strallc:4138829] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5b05064a13]
[strallc:4138829] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5b05120ce5]
[strallc:4138829] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5b56eb52c3]
[strallc:4138829] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5b56ebe7f9]
[strallc:4138829] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5b56e5f628]
[strallc:4138829] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5b56e62c2d]
[strallc:4138829] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5b56e62ea9]
[strallc:4138829] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5b6d8cbd23]
[strallc:4138829] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5b6d949b0f]
[strallc:4138829] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5b6d9593e5]
[strallc:4138829] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5b8f98e35d]
[strallc:4138829] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5b8f98e585]
[strallc:4138829] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_716dd2e3_413074318createSquareMatrixEv+0xfa)[0x55e0d64fb94a]
[strallc:4138829] [17] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55e0d64fd1bd]
[strallc:4138829] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5b6e5c425b]
[strallc:4138829] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5b6e5ca223]
[strallc:4138829] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5b6e5cc133]
[strallc:4138829] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5b6e5cccf7]
[strallc:4138829] [22] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55e0d64c735f]
[strallc:4138829] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5b6d229d90]
[strallc:4138829] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5b6d229e40]
[strallc:4138829] [25] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55e0d64c7565]
[strallc:4138829] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 04 06:45 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runBLASUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.48e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000191 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.32e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.663 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.67e-05 sec)
[strallc:4138841] *** Process received signal ***
[strallc:4138841] Signal: Floating point exception (8)
[strallc:4138841] Signal code: Invalid floating point operation (7)
[strallc:4138841] Failing at address: 0x7ff97c348120
[strallc:4138841] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff9fc042520]
[strallc:4138841] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff97c348120]
[strallc:4138841] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff97c2c8c1a]
[strallc:4138841] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff97c3683e3]
[strallc:4138841] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff97c064a13]
[strallc:4138841] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff97c120ce5]
[strallc:4138841] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff97eab52c3]
[strallc:4138841] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff97eabe7f9]
[strallc:4138841] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff97ea5f628]
[strallc:4138841] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff97ea62c2d]
[strallc:4138841] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff97ea62ea9]
[strallc:4138841] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff9fc692d23]
[strallc:4138841] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffa00f49b0f]
[strallc:4138841] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffa00f593e5]
[strallc:4138841] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ffa071f435d]
[strallc:4138841] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffa071f4585]
[strallc:4138841] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55bec0891da8]
[strallc:4138841] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffa0719725b]
[strallc:4138841] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffa0719d223]
[strallc:4138841] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffa0719f133]
[strallc:4138841] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffa0719fcf7]
[strallc:4138841] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(main+0x4f)[0x55bec089008f]
[strallc:4138841] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff9fc029d90]
[strallc:4138841] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff9fc029e40]
[strallc:4138841] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(_start+0x25)[0x55bec0890295]
[strallc:4138841] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.77 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 04 06:45 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectroThermalUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.17e-06)

Running unit tests ...

[strallc:4138853] *** Process received signal ***
[strallc:4138853] Signal: Floating point exception (8)
[strallc:4138853] Signal code: Invalid floating point operation (7)
[strallc:4138853] Failing at address: 0x7f780e948120
[strallc:4138853] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7876842520]
[strallc:4138853] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f780e948120]
[strallc:4138853] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f780e8c8c1a]
[strallc:4138853] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f780e9683e3]
[strallc:4138853] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f780e664a13]
[strallc:4138853] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f780e720ce5]
[strallc:4138853] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f78604b52c3]
[strallc:4138853] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f78604be7f9]
[strallc:4138853] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f786045f628]
[strallc:4138853] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7860462c2d]
[strallc:4138853] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7860462ea9]
[strallc:4138853] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7876f96d23]
[strallc:4138853] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7877390b0f]
[strallc:4138853] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f78773a03e5]
[strallc:4138853] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7898fc935d]
[strallc:4138853] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7898fc9585]
[strallc:4138853] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55a8cc2270a2]
[strallc:4138853] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7898f6c25b]
[strallc:4138853] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7898f72223]
[strallc:4138853] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7898f74133]
[strallc:4138853] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7898f74cf7]
[strallc:4138853] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55a8cc21f2ef]
[strallc:4138853] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7876829d90]
[strallc:4138853] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7876829e40]
[strallc:4138853] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55a8cc21f4f5]
[strallc:4138853] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 04 06:45 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.94e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000319 sec)
[strallc:4138865] *** Process received signal ***
[strallc:4138865] Signal: Floating point exception (8)
[strallc:4138865] Signal code: Invalid floating point operation (7)
[strallc:4138865] Failing at address: 0x7fe2a6948120
[strallc:4138865] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe30e842520]
[strallc:4138865] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe2a6948120]
[strallc:4138865] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe2a68c8c1a]
[strallc:4138865] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe2a69683e3]
[strallc:4138865] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe2a6664a13]
[strallc:4138865] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe2a6720ce5]
[strallc:4138865] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe2f84b52c3]
[strallc:4138865] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe2f84be7f9]
[strallc:4138865] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe2f845f628]
[strallc:4138865] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe2f8462c2d]
[strallc:4138865] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe2f8462ea9]
[strallc:4138865] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe30fec4d23]
[strallc:4138865] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe30f390b0f]
[strallc:4138865] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe30f3a03e5]
[strallc:4138865] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe33104235d]
[strallc:4138865] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe331042585]
[strallc:4138865] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x560325d7c408]
[strallc:4138865] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe30ffc425b]
[strallc:4138865] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe30ffca223]
[strallc:4138865] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe30ffcc133]
[strallc:4138865] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe30ffcccf7]
[strallc:4138865] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x560325d738ff]
[strallc:4138865] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe30e829d90]
[strallc:4138865] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe30e829e40]
[strallc:4138865] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x560325d73b05]
[strallc:4138865] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 04 06:45 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.89e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000163 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000115 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.8e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.73e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.22e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.29e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.23e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.18e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (2.95e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000107 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.99e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.71e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.71e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.76e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.38e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.39e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.92e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.6e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.87e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.9e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.4e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.39e-05 sec)

Total Time: 0.00155 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 04 06:45 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.66e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000352 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.49e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000249 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000977 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000155 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000979 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000136 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000446 sec)

Total Time: 0.00354 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 04 06:45 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMaterialBasisUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.02e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000231 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.53e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000135 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000117 sec)

Total Time: 0.000625 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 04 06:45 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runReadDataUnitTests" start time: Dec 04 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (4.93e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.27e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.73e-05 sec)
[strallc:4138913] *** Process received signal ***
[strallc:4138913] Signal: Floating point exception (8)
[strallc:4138913] Signal code: Invalid floating point operation (7)
[strallc:4138913] Failing at address: 0x7f0aa4148120
[strallc:4138913] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b0c042520]
[strallc:4138913] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0aa4148120]
[strallc:4138913] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0aa40c8c1a]
[strallc:4138913] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0aa41683e3]
[strallc:4138913] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0aa3e64a13]
[strallc:4138913] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0aa3f20ce5]
[strallc:4138913] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0af5cb52c3]
[strallc:4138913] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0af5cbe7f9]
[strallc:4138913] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0af5c5f628]
[strallc:4138913] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0af5c62c2d]
[strallc:4138913] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0af5c62ea9]
[strallc:4138913] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b2e717d23]
[strallc:4138913] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b0d349b0f]
[strallc:4138913] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b0d3593e5]
[strallc:4138913] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0b2e87f35d]
[strallc:4138913] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b2e87f585]
[strallc:4138913] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x560a0f49c3c7]
[strallc:4138913] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b2e82225b]
[strallc:4138913] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b2e828223]
[strallc:4138913] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b2e82a133]
[strallc:4138913] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b2e82acf7]
[strallc:4138913] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(main+0x4f)[0x560a0f496eef]
[strallc:4138913] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b0c029d90]
[strallc:4138913] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b0c029e40]
[strallc:4138913] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(_start+0x25)[0x560a0f4970f5]
[strallc:4138913] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 04 06:46 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.92e-06)

Running unit tests ...

[strallc:4138925] *** Process received signal ***
[strallc:4138925] Signal: Floating point exception (8)
[strallc:4138925] Signal code: Invalid floating point operation (7)
[strallc:4138925] Failing at address: 0x7f9b17148120
[strallc:4138925] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9b7f042520]
[strallc:4138925] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9b17148120]
[strallc:4138925] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9b170c8c1a]
[strallc:4138925] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9b171683e3]
[strallc:4138925] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9b16e64a13]
[strallc:4138925] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9b16f20ce5]
[strallc:4138925] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9b68cb52c3]
[strallc:4138925] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9b68cbe7f9]
[strallc:4138925] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9b68c5f628]
[strallc:4138925] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9b68c62c2d]
[strallc:4138925] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9b68c62ea9]
[strallc:4138925] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9b7f6cbd23]
[strallc:4138925] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9b7f749b0f]
[strallc:4138925] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9b7f7593e5]
[strallc:4138925] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f9ba179135d]
[strallc:4138925] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9ba1791585]
[strallc:4138925] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x5626fef8fe74]
[strallc:4138925] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9b803c425b]
[strallc:4138925] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9b803ca223]
[strallc:4138925] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9b803cc133]
[strallc:4138925] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9b803cccf7]
[strallc:4138925] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x5626fef8beef]
[strallc:4138925] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9b7f029d90]
[strallc:4138925] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9b7f029e40]
[strallc:4138925] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x5626fef8c0f5]
[strallc:4138925] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 04 06:46 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElementUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.07e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.56e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.68e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000115 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (5.83e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.93e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.89e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.96e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.33e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (1.99e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.17e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.92e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.06e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000199 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.00018 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.42e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.65e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.44e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.57e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.69e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.56e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.64e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.47e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.05e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.78e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.33e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.58e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.83e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.86e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.84e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.31e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.11e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.05e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.53e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.02e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.07e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.37e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.16e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.78e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.35e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.21e-05 sec)
[strallc:4138937] *** Process received signal ***
[strallc:4138937] Signal: Floating point exception (8)
[strallc:4138937] Signal code: Invalid floating point operation (7)
[strallc:4138937] Failing at address: 0x7f3149548120
[strallc:4138937] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f31d2a42520]
[strallc:4138937] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3149548120]
[strallc:4138937] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f31494c8c1a]
[strallc:4138937] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f31495683e3]
[strallc:4138937] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3149264a13]
[strallc:4138937] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3149320ce5]
[strallc:4138937] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3170cb52c3]
[strallc:4138937] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3170cbe7f9]
[strallc:4138937] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3170c5f628]
[strallc:4138937] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3170c62c2d]
[strallc:4138937] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3170c62ea9]
[strallc:4138937] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f31d2c70d23]
[strallc:4138937] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f31d3062b0f]
[strallc:4138937] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f31d30723e5]
[strallc:4138937] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f31d3c3835d]
[strallc:4138937] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f31d3c38585]
[strallc:4138937] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55ca59c04cb1]
[strallc:4138937] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f31d37c425b]
[strallc:4138937] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f31d37ca223]
[strallc:4138937] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f31d37cc133]
[strallc:4138937] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f31d37cccf7]
[strallc:4138937] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(main+0x4f)[0x55ca59bc998f]
[strallc:4138937] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f31d2a29d90]
[strallc:4138937] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f31d2a29e40]
[strallc:4138937] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(_start+0x25)[0x55ca59bc9b95]
[strallc:4138937] *** End of error message ***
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
"runElementUnitTests" end time: Dec 04 06:46 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000286 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.86e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.87e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.95e-06 sec)

Total Time: 0.000457 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 04 06:46 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runTensorNormUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000326 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000171 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.00074 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 04 06:46 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.73e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.63e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.71e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.51e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.48e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.84e-05 sec)

Total Time: 0.000296 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 04 06:46 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermostaticUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.62e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000156 sec)
[strallc:4138985] *** Process received signal ***
[strallc:4138985] Signal: Floating point exception (8)
[strallc:4138985] Signal code: Invalid floating point operation (7)
[strallc:4138985] Failing at address: 0x7f0cc5148120
[strallc:4138985] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0d2d042520]
[strallc:4138985] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0cc5148120]
[strallc:4138985] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0cc50c8c1a]
[strallc:4138985] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0cc51683e3]
[strallc:4138985] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0cc4e64a13]
[strallc:4138985] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0cc4f20ce5]
[strallc:4138985] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0ceccb52c3]
[strallc:4138985] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0ceccbe7f9]
[strallc:4138985] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0cecc5f628]
[strallc:4138985] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0cecc62c2d]
[strallc:4138985] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0cecc62ea9]
[strallc:4138985] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0d2d6cbd23]
[strallc:4138985] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0d2d749b0f]
[strallc:4138985] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0d2d7593e5]
[strallc:4138985] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0d4f70835d]
[strallc:4138985] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0d4f708585]
[strallc:4138985] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c588714488]
[strallc:4138985] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0d2e3c425b]
[strallc:4138985] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0d2e3ca223]
[strallc:4138985] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0d2e3cc133]
[strallc:4138985] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0d2e3cccf7]
[strallc:4138985] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55c58870292f]
[strallc:4138985] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0d2d029d90]
[strallc:4138985] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0d2d029e40]
[strallc:4138985] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55c588702b35]
[strallc:4138985] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 04 06:46 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastostaticUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.65e-06)

Running unit tests ...

[strallc:4138997] *** Process received signal ***
[strallc:4138997] Signal: Floating point exception (8)
[strallc:4138997] Signal code: Invalid floating point operation (7)
[strallc:4138997] Failing at address: 0x7f60c0f48120
[strallc:4138997] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6128e42520]
[strallc:4138997] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f60c0f48120]
[strallc:4138997] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f60c0ec8c1a]
[strallc:4138997] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f60c0f683e3]
[strallc:4138997] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f60c0c64a13]
[strallc:4138997] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f60c0d20ce5]
[strallc:4138997] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6112ab52c3]
[strallc:4138997] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6112abe7f9]
[strallc:4138997] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6112a5f628]
[strallc:4138997] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6112a62c2d]
[strallc:4138997] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6112a62ea9]
[strallc:4138997] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f61294cbd23]
[strallc:4138997] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6129549b0f]
[strallc:4138997] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f61295593e5]
[strallc:4138997] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f614b56e35d]
[strallc:4138997] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f614b56e585]
[strallc:4138997] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55dfefddf1f3]
[strallc:4138997] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f612a1c425b]
[strallc:4138997] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f612a1ca223]
[strallc:4138997] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f612a1cc133]
[strallc:4138997] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f612a1cccf7]
[strallc:4138997] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55dfefdcd13f]
[strallc:4138997] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6128e29d90]
[strallc:4138997] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6128e29e40]
[strallc:4138997] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55dfefdcd345]
[strallc:4138997] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 04 06:46 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:4139009] *** Process received signal ***
[strallc:4139009] Signal: Floating point exception (8)
[strallc:4139009] Signal code: Invalid floating point operation (7)
[strallc:4139009] Failing at address: 0x7f0051148120
[strallc:4139009] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f00b9042520]
[strallc:4139009] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0051148120]
[strallc:4139009] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f00510c8c1a]
[strallc:4139009] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f00511683e3]
[strallc:4139009] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0050e64a13]
[strallc:4139009] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0050f20ce5]
[strallc:4139009] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f00a2cb52c3]
[strallc:4139009] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f00a2cbe7f9]
[strallc:4139009] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f00a2c5f628]
[strallc:4139009] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f00a2c62c2d]
[strallc:4139009] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f00a2c62ea9]
[strallc:4139009] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f00ba705d23]
[strallc:4139009] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f00b9b90b0f]
[strallc:4139009] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f00b9ba03e5]
[strallc:4139009] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f00db88a35d]
[strallc:4139009] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f00db88a585]
[strallc:4139009] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55ed8e03f863]
[strallc:4139009] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f00ba7c425b]
[strallc:4139009] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f00ba7ca223]
[strallc:4139009] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f00ba7cc133]
[strallc:4139009] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f00ba7cccf7]
[strallc:4139009] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55ed8e02bd5f]
[strallc:4139009] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f00b9029d90]
[strallc:4139009] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f00b9029e40]
[strallc:4139009] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55ed8e02bf65]
[strallc:4139009] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 04 06:46 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermoelasticUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.89e-06)

Running unit tests ...

[strallc:4139021] *** Process received signal ***
[strallc:4139021] Signal: Floating point exception (8)
[strallc:4139021] Signal code: Invalid floating point operation (7)
[strallc:4139021] Failing at address: 0x7f9ee9f48120
[strallc:4139021] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9f51e42520]
[strallc:4139021] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9ee9f48120]
[strallc:4139021] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9ee9ec8c1a]
[strallc:4139021] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9ee9f683e3]
[strallc:4139021] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9ee9c64a13]
[strallc:4139021] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9ee9d20ce5]
[strallc:4139021] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9f3bab52c3]
[strallc:4139021] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9f3babe7f9]
[strallc:4139021] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9f3ba5f628]
[strallc:4139021] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9f3ba62c2d]
[strallc:4139021] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9f3ba62ea9]
[strallc:4139021] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9f53505d23]
[strallc:4139021] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9f52990b0f]
[strallc:4139021] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9f529a03e5]
[strallc:4139021] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f9f74693605]
[strallc:4139021] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x5643fc4349e4]
[strallc:4139021] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9f535c425b]
[strallc:4139021] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9f535ca223]
[strallc:4139021] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9f535cc133]
[strallc:4139021] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9f535cccf7]
[strallc:4139021] [20] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5643fc43037f]
[strallc:4139021] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9f51e29d90]
[strallc:4139021] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9f51e29e40]
[strallc:4139021] [23] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5643fc430585]
[strallc:4139021] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 04 06:46 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runAugLagStressUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.64e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000129 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.43e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.89e-05 sec)
[strallc:4139033] *** Process received signal ***
[strallc:4139033] Signal: Floating point exception (8)
[strallc:4139033] Signal code: Invalid floating point operation (7)
[strallc:4139033] Failing at address: 0x7f61d2b48120
[strallc:4139033] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6230e42520]
[strallc:4139033] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f61d2b48120]
[strallc:4139033] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f61d2ac8c1a]
[strallc:4139033] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f61d2b683e3]
[strallc:4139033] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f61d2864a13]
[strallc:4139033] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f61d2920ce5]
[strallc:4139033] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f62208b52c3]
[strallc:4139033] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f62208be7f9]
[strallc:4139033] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f622085f628]
[strallc:4139033] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6220862c2d]
[strallc:4139033] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6220862ea9]
[strallc:4139033] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f62366cbd23]
[strallc:4139033] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6236749b0f]
[strallc:4139033] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f62367593e5]
[strallc:4139033] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f625d6b235d]
[strallc:4139033] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f625d6b2585]
[strallc:4139033] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x560138b8a80e]
[strallc:4139033] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f623c5c425b]
[strallc:4139033] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f623c5ca223]
[strallc:4139033] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f623c5cc133]
[strallc:4139033] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f623c5cccf7]
[strallc:4139033] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(main+0x4f)[0x560138b78a6f]
[strallc:4139033] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6230e29d90]
[strallc:4139033] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6230e29e40]
[strallc:4139033] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(_start+0x25)[0x560138b78c75]
[strallc:4139033] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 04 06:46 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectrostaticsUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

[strallc:4139045] *** Process received signal ***
[strallc:4139045] Signal: Floating point exception (8)
[strallc:4139045] Signal code: Invalid floating point operation (7)
[strallc:4139045] Failing at address: 0x7f976d748120
[strallc:4139045] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f97d5642520]
[strallc:4139045] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f976d748120]
[strallc:4139045] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f976d6c8c1a]
[strallc:4139045] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f976d7683e3]
[strallc:4139045] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f976d464a13]
[strallc:4139045] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f976d520ce5]
[strallc:4139045] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f97bf2b52c3]
[strallc:4139045] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f97bf2be7f9]
[strallc:4139045] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f97bf25f628]
[strallc:4139045] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f97bf262c2d]
[strallc:4139045] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f97bf262ea9]
[strallc:4139045] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f97d5d96d23]
[strallc:4139045] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f97d6170b0f]
[strallc:4139045] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f97d61803e5]
[strallc:4139045] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f97f7dab35d]
[strallc:4139045] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97f7dab585]
[strallc:4139045] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5597674adb78]
[strallc:4139045] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f97f7d4e25b]
[strallc:4139045] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f97f7d54223]
[strallc:4139045] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f97f7d56133]
[strallc:4139045] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f97f7d56cf7]
[strallc:4139045] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5597674a7caf]
[strallc:4139045] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f97d5629d90]
[strallc:4139045] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f97d5629e40]
[strallc:4139045] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5597674a7eb5]
[strallc:4139045] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 04 06:46 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectroelasticUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.49e-06)

Running unit tests ...

[strallc:4139057] *** Process received signal ***
[strallc:4139057] Signal: Floating point exception (8)
[strallc:4139057] Signal code: Invalid floating point operation (7)
[strallc:4139057] Failing at address: 0x7f79edf48120
[strallc:4139057] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7a55e42520]
[strallc:4139057] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f79edf48120]
[strallc:4139057] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f79edec8c1a]
[strallc:4139057] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f79edf683e3]
[strallc:4139057] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f79edc64a13]
[strallc:4139057] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f79edd20ce5]
[strallc:4139057] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7a3fab52c3]
[strallc:4139057] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7a3fabe7f9]
[strallc:4139057] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7a3fa5f628]
[strallc:4139057] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7a3fa62c2d]
[strallc:4139057] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7a3fa62ea9]
[strallc:4139057] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7a57505d23]
[strallc:4139057] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7a56990b0f]
[strallc:4139057] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7a569a03e5]
[strallc:4139057] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7a7868835d]
[strallc:4139057] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7a78688585]
[strallc:4139057] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55beed2d0960]
[strallc:4139057] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7a575c425b]
[strallc:4139057] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7a575ca223]
[strallc:4139057] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7a575cc133]
[strallc:4139057] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7a575cccf7]
[strallc:4139057] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55beed2cd8ff]
[strallc:4139057] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7a55e29d90]
[strallc:4139057] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7a55e29e40]
[strallc:4139057] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55beed2cdb05]
[strallc:4139057] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 04 06:46 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.07e-06)

Running unit tests ...

[strallc:4139069] *** Process received signal ***
[strallc:4139069] Signal: Floating point exception (8)
[strallc:4139069] Signal code: Invalid floating point operation (7)
[strallc:4139069] Failing at address: 0x7f7341b48120
[strallc:4139069] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f73a9a42520]
[strallc:4139069] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7341b48120]
[strallc:4139069] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7341ac8c1a]
[strallc:4139069] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7341b683e3]
[strallc:4139069] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7341864a13]
[strallc:4139069] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7341920ce5]
[strallc:4139069] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f73936b52c3]
[strallc:4139069] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f73936be7f9]
[strallc:4139069] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f739365f628]
[strallc:4139069] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7393662c2d]
[strallc:4139069] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7393662ea9]
[strallc:4139069] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f73ab0e5d23]
[strallc:4139069] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f73aa590b0f]
[strallc:4139069] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f73aa5a03e5]
[strallc:4139069] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f73cc264605]
[strallc:4139069] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x560451ccb7c3]
[strallc:4139069] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f73ab1c425b]
[strallc:4139069] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f73ab1ca223]
[strallc:4139069] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f73ab1cc133]
[strallc:4139069] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f73ab1cccf7]
[strallc:4139069] [20] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x560451cc84cf]
[strallc:4139069] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f73a9a29d90]
[strallc:4139069] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f73a9a29e40]
[strallc:4139069] [23] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x560451cc86d5]
[strallc:4139069] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 04 06:46 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.41e-06)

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
             time for copying A into supernodes:                0.000063 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000108 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000052 s
             total time spent:                                  0.000064 s

TachoSolver: Release
====================
[Passed] (0.000993 sec)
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
[Passed] (0.000512 sec)
[strallc:4139081] *** Process received signal ***
[strallc:4139081] Signal: Floating point exception (8)
[strallc:4139081] Signal code: Invalid floating point operation (7)
[strallc:4139081] Failing at address: 0x7f1461548120
[strallc:4139081] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f14c6c42520]
[strallc:4139081] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1461548120]
[strallc:4139081] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f14614c8c1a]
[strallc:4139081] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f14615683e3]
[strallc:4139081] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1461264a13]
[strallc:4139081] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1461320ce5]
[strallc:4139081] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f14886b52c3]
[strallc:4139081] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f14886be7f9]
[strallc:4139081] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f148865f628]
[strallc:4139081] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1488662c2d]
[strallc:4139081] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1488662ea9]
[strallc:4139081] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f14c72cbd23]
[strallc:4139081] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f14c7349b0f]
[strallc:4139081] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f14c73593e5]
[strallc:4139081] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f14ec00235d]
[strallc:4139081] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f14ec002585]
[strallc:4139081] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5623d25a80f6]
[strallc:4139081] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f14c7fc425b]
[strallc:4139081] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f14c7fca223]
[strallc:4139081] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f14c7fcc133]
[strallc:4139081] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f14c7fcccf7]
[strallc:4139081] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5623d258dadf]
[strallc:4139081] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f14c6c29d90]
[strallc:4139081] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f14c6c29e40]
[strallc:4139081] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5623d258dce5]
[strallc:4139081] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 04 06:46 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.24e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000188 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.00012 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000176 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000178 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000128 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000142 sec)
[strallc:4139093] *** Process received signal ***
[strallc:4139093] Signal: Floating point exception (8)
[strallc:4139093] Signal code: Invalid floating point operation (7)
[strallc:4139093] Failing at address: 0x7f832f548120
[strallc:4139093] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f838d842520]
[strallc:4139093] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f832f548120]
[strallc:4139093] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f832f4c8c1a]
[strallc:4139093] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f832f5683e3]
[strallc:4139093] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f832f264a13]
[strallc:4139093] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f832f320ce5]
[strallc:4139093] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f837d2b52c3]
[strallc:4139093] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f837d2be7f9]
[strallc:4139093] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f837d25f628]
[strallc:4139093] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f837d262c2d]
[strallc:4139093] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f837d262ea9]
[strallc:4139093] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8398e70d23]
[strallc:4139093] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8393149b0f]
[strallc:4139093] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f83931593e5]
[strallc:4139093] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f83ba0e235d]
[strallc:4139093] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f83ba0e2585]
[strallc:4139093] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55c60e21ae09]
[strallc:4139093] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f83b9f5225b]
[strallc:4139093] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f83b9f58223]
[strallc:4139093] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f83b9f5a133]
[strallc:4139093] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f83b9f5acf7]
[strallc:4139093] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55c60e20fe1f]
[strallc:4139093] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f838d829d90]
[strallc:4139093] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f838d829e40]
[strallc:4139093] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55c60e210025]
[strallc:4139093] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 04 06:46 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-06)

Running unit tests ...

[strallc:4139105] *** Process received signal ***
[strallc:4139105] Signal: Floating point exception (8)
[strallc:4139105] Signal code: Invalid floating point operation (7)
[strallc:4139105] Failing at address: 0x7fe6c3348120
[strallc:4139105] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe721642520]
[strallc:4139105] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe6c3348120]
[strallc:4139105] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe6c32c8c1a]
[strallc:4139105] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe6c33683e3]
[strallc:4139105] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe6c3064a13]
[strallc:4139105] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe6c3120ce5]
[strallc:4139105] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe7110b52c3]
[strallc:4139105] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe7110be7f9]
[strallc:4139105] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe71105f628]
[strallc:4139105] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe711062c2d]
[strallc:4139105] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe711062ea9]
[strallc:4139105] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe726f05d23]
[strallc:4139105] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe722949b0f]
[strallc:4139105] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe7229593e5]
[strallc:4139105] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe74ddea35d]
[strallc:4139105] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe74ddea585]
[strallc:4139105] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x556c43489e95]
[strallc:4139105] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe726fc425b]
[strallc:4139105] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe726fca223]
[strallc:4139105] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe726fcc133]
[strallc:4139105] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe726fcccf7]
[strallc:4139105] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x556c4347ffef]
[strallc:4139105] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe721629d90]
[strallc:4139105] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe721629e40]
[strallc:4139105] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x556c434801f5]
[strallc:4139105] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 04 06:46 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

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
             time for copying A into supernodes:                0.000086 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000140 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000069 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.69 sec)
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
[Passed] (0.0255 sec)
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000041 s
             time for numeric factorization:                    0.000102 s
             total time spent:                                  0.000144 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000069 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000099 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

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
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000023 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000056 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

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
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000047 s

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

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
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000065 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000091 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000048 s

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
[Passed] (0.254 sec)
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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000019 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000030 s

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
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0328 sec)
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
[Passed] (0.0258 sec)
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000076 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000105 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000062 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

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
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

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
             time for numeric solve:                            0.000060 s
             total time spent:                                  0.000078 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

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
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000058 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             total time spent:                                  0.000066 s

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
[Passed] (0.246 sec)

Total Time: 1.27 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.47 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 04 06:46 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.91e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000155 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.73e-05 sec)
[strallc:4139129] *** Process received signal ***
[strallc:4139129] Signal: Floating point exception (8)
[strallc:4139129] Signal code: Invalid floating point operation (7)
[strallc:4139129] Failing at address: 0x7f16bd948120
[strallc:4139129] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1725842520]
[strallc:4139129] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f16bd948120]
[strallc:4139129] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f16bd8c8c1a]
[strallc:4139129] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f16bd9683e3]
[strallc:4139129] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f16bd664a13]
[strallc:4139129] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f16bd720ce5]
[strallc:4139129] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f170f4b52c3]
[strallc:4139129] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f170f4be7f9]
[strallc:4139129] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f170f45f628]
[strallc:4139129] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f170f462c2d]
[strallc:4139129] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f170f462ea9]
[strallc:4139129] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1726f05d23]
[strallc:4139129] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1726390b0f]
[strallc:4139129] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f17263a03e5]
[strallc:4139129] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f17480a335d]
[strallc:4139129] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f17480a3585]
[strallc:4139129] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55ffa1eb9e0b]
[strallc:4139129] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1726fc425b]
[strallc:4139129] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1726fca223]
[strallc:4139129] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1726fcc133]
[strallc:4139129] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1726fcccf7]
[strallc:4139129] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55ffa1ea32cf]
[strallc:4139129] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1725829d90]
[strallc:4139129] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1725829e40]
[strallc:4139129] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55ffa1ea34d5]
[strallc:4139129] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 04 06:46 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.07e-06)

Running unit tests ...

[strallc:4139141] *** Process received signal ***
[strallc:4139141] Signal: Floating point exception (8)
[strallc:4139141] Signal code: Invalid floating point operation (7)
[strallc:4139141] Failing at address: 0x7f73c8548120
[strallc:4139141] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7430442520]
[strallc:4139141] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f73c8548120]
[strallc:4139141] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f73c84c8c1a]
[strallc:4139141] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f73c85683e3]
[strallc:4139141] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f73c8264a13]
[strallc:4139141] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f73c8320ce5]
[strallc:4139141] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f741a0b52c3]
[strallc:4139141] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f741a0be7f9]
[strallc:4139141] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f741a05f628]
[strallc:4139141] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f741a062c2d]
[strallc:4139141] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f741a062ea9]
[strallc:4139141] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7431b05d23]
[strallc:4139141] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7430f90b0f]
[strallc:4139141] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7430fa03e5]
[strallc:4139141] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7452ca435d]
[strallc:4139141] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7452ca4585]
[strallc:4139141] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x559aad050d01]
[strallc:4139141] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7431bc425b]
[strallc:4139141] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7431bca223]
[strallc:4139141] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7431bcc133]
[strallc:4139141] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7431bcccf7]
[strallc:4139141] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x559aad02d92f]
[strallc:4139141] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7430429d90]
[strallc:4139141] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7430429e40]
[strallc:4139141] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x559aad02db35]
[strallc:4139141] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 04 06:46 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.58e-06)

Running unit tests ...

[strallc:4139153] *** Process received signal ***
[strallc:4139153] Signal: Floating point exception (8)
[strallc:4139153] Signal code: Invalid floating point operation (7)
[strallc:4139153] Failing at address: 0x7f60b3b48120
[strallc:4139153] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6111e42520]
[strallc:4139153] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f60b3b48120]
[strallc:4139153] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f60b3ac8c1a]
[strallc:4139153] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f60b3b683e3]
[strallc:4139153] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f60b3864a13]
[strallc:4139153] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f60b3920ce5]
[strallc:4139153] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f61018b52c3]
[strallc:4139153] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f61018be7f9]
[strallc:4139153] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f610185f628]
[strallc:4139153] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6101862c2d]
[strallc:4139153] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6101862ea9]
[strallc:4139153] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6117705d23]
[strallc:4139153] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6113149b0f]
[strallc:4139153] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f61131593e5]
[strallc:4139153] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f613e50735d]
[strallc:4139153] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f613e507585]
[strallc:4139153] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55a39b714ad3]
[strallc:4139153] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f61177c425b]
[strallc:4139153] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f61177ca223]
[strallc:4139153] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f61177cc133]
[strallc:4139153] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f61177cccf7]
[strallc:4139153] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55a39b7031ff]
[strallc:4139153] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6111e29d90]
[strallc:4139153] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6111e29e40]
[strallc:4139153] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55a39b703405]
[strallc:4139153] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 04 06:46 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runTachoSolverUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.87e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.785e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 6.627e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000076 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000129 s

ExternalInterface:: factorize time 0.000155427
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000055 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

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

tacho:: solve time (10) = 0.000395932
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

tacho:: solve time (10) = 0.000337276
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

ExternalInterface:: analyze time 4.9969e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.334e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000053 s

ExternalInterface:: factorize time 6.7041e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000041 s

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

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000384067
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
             total time spent:                                  0.000024 s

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
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000026 s

tacho:: solve time (10) = 0.000358304
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00237 sec)

Total Time: 0.00246 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 04 06:46 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMeshMapUnitTests" start time: Dec 04 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.83e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0122 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00751 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00469 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00224 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00662 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000165 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.83e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.0062 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00616 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00577 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00296 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00685 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00633 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00355 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00686 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.217 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.28 sec)

Total Time: 8.61 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.74 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 04 06:47 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 04 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000107 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.2e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.9e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.7e-05 sec)

Total Time: 0.000582 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 04 06:47 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 04 06:47 MST
