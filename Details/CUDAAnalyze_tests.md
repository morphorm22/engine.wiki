Start testing: Dec 02 06:46 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 02 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.52e-06)

Running unit tests ...

[strallc:904918] *** Process received signal ***
[strallc:904918] Signal: Floating point exception (8)
[strallc:904918] Signal code: Invalid floating point operation (7)
[strallc:904918] Failing at address: 0x7fa07cb48120
[strallc:904918] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa0e4a42520]
[strallc:904918] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa07cb48120]
[strallc:904918] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa07cac8c1a]
[strallc:904918] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa07cb683e3]
[strallc:904918] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa07c864a13]
[strallc:904918] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa07c920ce5]
[strallc:904918] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa0a46b52c3]
[strallc:904918] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa0a46be7f9]
[strallc:904918] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa0a465f628]
[strallc:904918] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa0a4662c2d]
[strallc:904918] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa0a4662ea9]
[strallc:904918] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa0e50cbd23]
[strallc:904918] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa0e5149b0f]
[strallc:904918] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa0e51593e5]
[strallc:904918] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa10710b35d]
[strallc:904918] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa10710b585]
[strallc:904918] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests64_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_80b41ad7_89683218createSquareMatrixEv+0xfa)[0x556954ebd94a]
[strallc:904918] [17] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x556954ebf1bd]
[strallc:904918] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa0e5dc425b]
[strallc:904918] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa0e5dca223]
[strallc:904918] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa0e5dcc133]
[strallc:904918] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa0e5dcccf7]
[strallc:904918] [22] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x556954e8935f]
[strallc:904918] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa0e4a29d90]
[strallc:904918] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa0e4a29e40]
[strallc:904918] [25] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x556954e89565]
[strallc:904918] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 02 06:46 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runBLASUnitTests" start time: Dec 02 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000189 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.06e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.665 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.61e-05 sec)
[strallc:904931] *** Process received signal ***
[strallc:904931] Signal: Floating point exception (8)
[strallc:904931] Signal code: Invalid floating point operation (7)
[strallc:904931] Failing at address: 0x7fbe63748120
[strallc:904931] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbee3442520]
[strallc:904931] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbe63748120]
[strallc:904931] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe636c8c1a]
[strallc:904931] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe637683e3]
[strallc:904931] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe63464a13]
[strallc:904931] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe63520ce5]
[strallc:904931] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbe65eb52c3]
[strallc:904931] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbe65ebe7f9]
[strallc:904931] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbe65e5f628]
[strallc:904931] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbe65e62c2d]
[strallc:904931] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbe65e62ea9]
[strallc:904931] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbee3a92d23]
[strallc:904931] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbee8349b0f]
[strallc:904931] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbee83593e5]
[strallc:904931] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbeee5cc35d]
[strallc:904931] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbeee5cc585]
[strallc:904931] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x559de5351da8]
[strallc:904931] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbeee56f25b]
[strallc:904931] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbeee575223]
[strallc:904931] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbeee577133]
[strallc:904931] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbeee577cf7]
[strallc:904931] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(main+0x4f)[0x559de535008f]
[strallc:904931] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbee3429d90]
[strallc:904931] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbee3429e40]
[strallc:904931] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(_start+0x25)[0x559de5350295]
[strallc:904931] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.78 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 02 06:47 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectroThermalUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:904943] *** Process received signal ***
[strallc:904943] Signal: Floating point exception (8)
[strallc:904943] Signal code: Invalid floating point operation (7)
[strallc:904943] Failing at address: 0x7f50ec348120
[strallc:904943] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5154242520]
[strallc:904943] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f50ec348120]
[strallc:904943] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f50ec2c8c1a]
[strallc:904943] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f50ec3683e3]
[strallc:904943] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f50ec064a13]
[strallc:904943] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f50ec120ce5]
[strallc:904943] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f513deb52c3]
[strallc:904943] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f513debe7f9]
[strallc:904943] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f513de5f628]
[strallc:904943] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f513de62c2d]
[strallc:904943] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f513de62ea9]
[strallc:904943] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5154996d23]
[strallc:904943] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5154d90b0f]
[strallc:904943] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5154da03e5]
[strallc:904943] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f51769d035d]
[strallc:904943] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f51769d0585]
[strallc:904943] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5558e21310a2]
[strallc:904943] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f517697325b]
[strallc:904943] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5176979223]
[strallc:904943] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f517697b133]
[strallc:904943] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f517697bcf7]
[strallc:904943] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5558e21292ef]
[strallc:904943] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5154229d90]
[strallc:904943] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5154229e40]
[strallc:904943] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5558e21294f5]
[strallc:904943] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 02 06:47 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.67e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000314 sec)
[strallc:904955] *** Process received signal ***
[strallc:904955] Signal: Floating point exception (8)
[strallc:904955] Signal code: Invalid floating point operation (7)
[strallc:904955] Failing at address: 0x7f6de8f48120
[strallc:904955] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6e50e42520]
[strallc:904955] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6de8f48120]
[strallc:904955] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6de8ec8c1a]
[strallc:904955] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6de8f683e3]
[strallc:904955] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6de8c64a13]
[strallc:904955] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6de8d20ce5]
[strallc:904955] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6e10ab52c3]
[strallc:904955] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6e10abe7f9]
[strallc:904955] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6e10a5f628]
[strallc:904955] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6e10a62c2d]
[strallc:904955] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6e10a62ea9]
[strallc:904955] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6e514cbd23]
[strallc:904955] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6e51549b0f]
[strallc:904955] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6e515593e5]
[strallc:904955] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6e7351c35d]
[strallc:904955] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6e7351c585]
[strallc:904955] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ddc3e3d408]
[strallc:904955] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6e521c425b]
[strallc:904955] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6e521ca223]
[strallc:904955] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6e521cc133]
[strallc:904955] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6e521cccf7]
[strallc:904955] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55ddc3e348ff]
[strallc:904955] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6e50e29d90]
[strallc:904955] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6e50e29e40]
[strallc:904955] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55ddc3e34b05]
[strallc:904955] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 02 06:47 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.54e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00015 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000114 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.88e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.9e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.38e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.3e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.66e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.45e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.32e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.25e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.08e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.00011 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.08e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.87e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.7e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.8e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.77e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.49e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.79e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.51e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.44e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.37e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.92e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.41e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.39e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.99e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.45e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.45e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.43e-05 sec)

Total Time: 0.00155 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 02 06:47 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.62e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000364 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.92e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000248 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00102 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000983 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000115 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.00043 sec)

Total Time: 0.00356 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 02 06:47 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMaterialBasisUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.71e-06)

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

[Passed] (5.46e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000151 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000117 sec)

Total Time: 0.000632 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 02 06:47 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runReadDataUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.29e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.35e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.73e-05 sec)
[strallc:905003] *** Process received signal ***
[strallc:905003] Signal: Floating point exception (8)
[strallc:905003] Signal code: Invalid floating point operation (7)
[strallc:905003] Failing at address: 0x7f2426948120
[strallc:905003] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f248e842520]
[strallc:905003] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2426948120]
[strallc:905003] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f24268c8c1a]
[strallc:905003] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f24269683e3]
[strallc:905003] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2426664a13]
[strallc:905003] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2426720ce5]
[strallc:905003] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f24784b52c3]
[strallc:905003] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f24784be7f9]
[strallc:905003] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f247845f628]
[strallc:905003] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2478462c2d]
[strallc:905003] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2478462ea9]
[strallc:905003] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f24b0ef2d23]
[strallc:905003] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f248fb49b0f]
[strallc:905003] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f248fb593e5]
[strallc:905003] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f24b105a35d]
[strallc:905003] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f24b105a585]
[strallc:905003] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5647511843c7]
[strallc:905003] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f24b0ffd25b]
[strallc:905003] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f24b1003223]
[strallc:905003] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f24b1005133]
[strallc:905003] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f24b1005cf7]
[strallc:905003] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(main+0x4f)[0x56475117eeef]
[strallc:905003] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f248e829d90]
[strallc:905003] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f248e829e40]
[strallc:905003] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(_start+0x25)[0x56475117f0f5]
[strallc:905003] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 02 06:47 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:905015] *** Process received signal ***
[strallc:905015] Signal: Floating point exception (8)
[strallc:905015] Signal code: Invalid floating point operation (7)
[strallc:905015] Failing at address: 0x7f6734548120
[strallc:905015] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f679c442520]
[strallc:905015] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6734548120]
[strallc:905015] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f67344c8c1a]
[strallc:905015] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f67345683e3]
[strallc:905015] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6734264a13]
[strallc:905015] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6734320ce5]
[strallc:905015] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f67860b52c3]
[strallc:905015] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f67860be7f9]
[strallc:905015] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f678605f628]
[strallc:905015] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6786062c2d]
[strallc:905015] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6786062ea9]
[strallc:905015] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f679dabfd23]
[strallc:905015] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f679cf90b0f]
[strallc:905015] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f679cfa03e5]
[strallc:905015] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f67bec3d35d]
[strallc:905015] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f67bec3d585]
[strallc:905015] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x556d18f9de74]
[strallc:905015] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f679dbc425b]
[strallc:905015] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f679dbca223]
[strallc:905015] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f679dbcc133]
[strallc:905015] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f679dbcccf7]
[strallc:905015] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x556d18f99eef]
[strallc:905015] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f679c429d90]
[strallc:905015] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f679c429e40]
[strallc:905015] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x556d18f9a0f5]
[strallc:905015] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 02 06:47 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElementUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.93e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.19e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.47e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (9.44e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (5.86e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.1e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.07e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.9e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.06e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.46e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (1.98e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.41e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.51e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.64e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000199 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000174 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.15e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.73e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (6.44e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.55e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.71e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000132 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.51e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.58e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.39e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.95e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.82e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.63e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.8e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.75e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.85e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.28e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.16e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.09e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.36e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.08e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (3.98e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.38e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.1e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.58e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.3e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (7.98e-05 sec)
[strallc:905027] *** Process received signal ***
[strallc:905027] Signal: Floating point exception (8)
[strallc:905027] Signal code: Invalid floating point operation (7)
[strallc:905027] Failing at address: 0x7f8483348120
[strallc:905027] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f850c842520]
[strallc:905027] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8483348120]
[strallc:905027] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f84832c8c1a]
[strallc:905027] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f84833683e3]
[strallc:905027] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8483064a13]
[strallc:905027] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8483120ce5]
[strallc:905027] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f84aaab52c3]
[strallc:905027] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f84aaabe7f9]
[strallc:905027] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f84aaa5f628]
[strallc:905027] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f84aaa62c2d]
[strallc:905027] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f84aaa62ea9]
[strallc:905027] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f850ca70d23]
[strallc:905027] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f850ce62b0f]
[strallc:905027] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f850ce723e5]
[strallc:905027] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f850da7a35d]
[strallc:905027] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f850da7a585]
[strallc:905027] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x563685e5bcb1]
[strallc:905027] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f850d5c425b]
[strallc:905027] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f850d5ca223]
[strallc:905027] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f850d5cc133]
[strallc:905027] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f850d5cccf7]
[strallc:905027] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(main+0x4f)[0x563685e2098f]
[strallc:905027] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f850c829d90]
[strallc:905027] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f850c829e40]
[strallc:905027] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(_start+0x25)[0x563685e20b95]
[strallc:905027] *** End of error message ***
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
"runElementUnitTests" end time: Dec 02 06:47 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000278 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.85e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.89e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.76e-06 sec)

Total Time: 0.00043 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 02 06:47 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runTensorNormUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.07e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000336 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000172 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.000753 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 02 06:47 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.97e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.96e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.7e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.49e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.44e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.72e-05 sec)

Total Time: 0.000293 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 02 06:47 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermostaticUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000159 sec)
[strallc:905075] *** Process received signal ***
[strallc:905075] Signal: Floating point exception (8)
[strallc:905075] Signal code: Invalid floating point operation (7)
[strallc:905075] Failing at address: 0x7f1be8f48120
[strallc:905075] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1c50e42520]
[strallc:905075] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1be8f48120]
[strallc:905075] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1be8ec8c1a]
[strallc:905075] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1be8f683e3]
[strallc:905075] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1be8c64a13]
[strallc:905075] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1be8d20ce5]
[strallc:905075] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1c10ab52c3]
[strallc:905075] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1c10abe7f9]
[strallc:905075] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1c10a5f628]
[strallc:905075] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1c10a62c2d]
[strallc:905075] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1c10a62ea9]
[strallc:905075] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1c514cbd23]
[strallc:905075] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1c51549b0f]
[strallc:905075] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1c515593e5]
[strallc:905075] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1c7351c35d]
[strallc:905075] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1c7351c585]
[strallc:905075] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x560fc9615488]
[strallc:905075] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1c521c425b]
[strallc:905075] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1c521ca223]
[strallc:905075] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1c521cc133]
[strallc:905075] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1c521cccf7]
[strallc:905075] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(main+0x4f)[0x560fc960392f]
[strallc:905075] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1c50e29d90]
[strallc:905075] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1c50e29e40]
[strallc:905075] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(_start+0x25)[0x560fc9603b35]
[strallc:905075] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 02 06:47 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastostaticUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.51e-06)

Running unit tests ...

[strallc:905087] *** Process received signal ***
[strallc:905087] Signal: Floating point exception (8)
[strallc:905087] Signal code: Invalid floating point operation (7)
[strallc:905087] Failing at address: 0x7f6568f48120
[strallc:905087] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f65d0e42520]
[strallc:905087] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6568f48120]
[strallc:905087] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6568ec8c1a]
[strallc:905087] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6568f683e3]
[strallc:905087] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6568c64a13]
[strallc:905087] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6568d20ce5]
[strallc:905087] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f65baab52c3]
[strallc:905087] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f65baabe7f9]
[strallc:905087] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f65baa5f628]
[strallc:905087] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f65baa62c2d]
[strallc:905087] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f65baa62ea9]
[strallc:905087] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f65d24fad23]
[strallc:905087] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f65d1990b0f]
[strallc:905087] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f65d19a03e5]
[strallc:905087] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f65f367735d]
[strallc:905087] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f65f3677585]
[strallc:905087] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f27c17f1f3]
[strallc:905087] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f65d25c425b]
[strallc:905087] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f65d25ca223]
[strallc:905087] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f65d25cc133]
[strallc:905087] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f65d25cccf7]
[strallc:905087] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55f27c16d13f]
[strallc:905087] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f65d0e29d90]
[strallc:905087] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f65d0e29e40]
[strallc:905087] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55f27c16d345]
[strallc:905087] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 02 06:47 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.87e-06)

Running unit tests ...

[strallc:905099] *** Process received signal ***
[strallc:905099] Signal: Floating point exception (8)
[strallc:905099] Signal code: Invalid floating point operation (7)
[strallc:905099] Failing at address: 0x7fab8a948120
[strallc:905099] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fabf2842520]
[strallc:905099] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fab8a948120]
[strallc:905099] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fab8a8c8c1a]
[strallc:905099] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fab8a9683e3]
[strallc:905099] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fab8a664a13]
[strallc:905099] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fab8a720ce5]
[strallc:905099] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fabdc4b52c3]
[strallc:905099] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fabdc4be7f9]
[strallc:905099] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fabdc45f628]
[strallc:905099] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fabdc462c2d]
[strallc:905099] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fabdc462ea9]
[strallc:905099] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fabf2f96d23]
[strallc:905099] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fabf3390b0f]
[strallc:905099] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fabf33a03e5]
[strallc:905099] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fac14fdd35d]
[strallc:905099] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fac14fdd585]
[strallc:905099] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x562514409863]
[strallc:905099] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fac14f8025b]
[strallc:905099] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fac14f86223]
[strallc:905099] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fac14f88133]
[strallc:905099] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fac14f88cf7]
[strallc:905099] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5625143f5d5f]
[strallc:905099] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fabf2829d90]
[strallc:905099] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fabf2829e40]
[strallc:905099] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5625143f5f65]
[strallc:905099] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 02 06:47 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermoelasticUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

[strallc:905111] *** Process received signal ***
[strallc:905111] Signal: Floating point exception (8)
[strallc:905111] Signal code: Invalid floating point operation (7)
[strallc:905111] Failing at address: 0x7fd021748120
[strallc:905111] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd089642520]
[strallc:905111] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd021748120]
[strallc:905111] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd0216c8c1a]
[strallc:905111] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd0217683e3]
[strallc:905111] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd021464a13]
[strallc:905111] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd021520ce5]
[strallc:905111] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd0732b52c3]
[strallc:905111] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd0732be7f9]
[strallc:905111] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd07325f628]
[strallc:905111] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd073262c2d]
[strallc:905111] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd073262ea9]
[strallc:905111] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd08ad05d23]
[strallc:905111] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd08a190b0f]
[strallc:905111] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd08a1a03e5]
[strallc:905111] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fd0abe96605]
[strallc:905111] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x5578c9e7b9e4]
[strallc:905111] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd08adc425b]
[strallc:905111] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd08adca223]
[strallc:905111] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd08adcc133]
[strallc:905111] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd08adcccf7]
[strallc:905111] [20] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5578c9e7737f]
[strallc:905111] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd089629d90]
[strallc:905111] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd089629e40]
[strallc:905111] [23] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5578c9e77585]
[strallc:905111] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 02 06:47 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runAugLagStressUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000132 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (0.0001 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.74e-05 sec)
[strallc:905123] *** Process received signal ***
[strallc:905123] Signal: Floating point exception (8)
[strallc:905123] Signal code: Invalid floating point operation (7)
[strallc:905123] Failing at address: 0x7f6bd6748120
[strallc:905123] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6c34a42520]
[strallc:905123] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6bd6748120]
[strallc:905123] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6bd66c8c1a]
[strallc:905123] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6bd67683e3]
[strallc:905123] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6bd6464a13]
[strallc:905123] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6bd6520ce5]
[strallc:905123] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6c244b52c3]
[strallc:905123] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6c244be7f9]
[strallc:905123] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6c2445f628]
[strallc:905123] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6c24462c2d]
[strallc:905123] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6c24462ea9]
[strallc:905123] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6c40070d23]
[strallc:905123] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6c3a349b0f]
[strallc:905123] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6c3a3593e5]
[strallc:905123] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6c612d935d]
[strallc:905123] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6c612d9585]
[strallc:905123] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x56010e6f780e]
[strallc:905123] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6c6114925b]
[strallc:905123] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6c6114f223]
[strallc:905123] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6c61151133]
[strallc:905123] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6c61151cf7]
[strallc:905123] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(main+0x4f)[0x56010e6e5a6f]
[strallc:905123] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6c34a29d90]
[strallc:905123] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6c34a29e40]
[strallc:905123] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(_start+0x25)[0x56010e6e5c75]
[strallc:905123] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 02 06:47 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectrostaticsUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

[strallc:905135] *** Process received signal ***
[strallc:905135] Signal: Floating point exception (8)
[strallc:905135] Signal code: Invalid floating point operation (7)
[strallc:905135] Failing at address: 0x7fd09b148120
[strallc:905135] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd103042520]
[strallc:905135] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd09b148120]
[strallc:905135] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd09b0c8c1a]
[strallc:905135] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd09b1683e3]
[strallc:905135] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd09ae64a13]
[strallc:905135] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd09af20ce5]
[strallc:905135] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd0eccb52c3]
[strallc:905135] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd0eccbe7f9]
[strallc:905135] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd0ecc5f628]
[strallc:905135] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd0ecc62c2d]
[strallc:905135] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd0ecc62ea9]
[strallc:905135] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd103bddd23]
[strallc:905135] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd104349b0f]
[strallc:905135] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd1043593e5]
[strallc:905135] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd1258cc35d]
[strallc:905135] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd1258cc585]
[strallc:905135] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5565a40deb78]
[strallc:905135] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd12573c25b]
[strallc:905135] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd125742223]
[strallc:905135] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd125744133]
[strallc:905135] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd125744cf7]
[strallc:905135] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5565a40d8caf]
[strallc:905135] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd103029d90]
[strallc:905135] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd103029e40]
[strallc:905135] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5565a40d8eb5]
[strallc:905135] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 02 06:47 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectroelasticUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.25e-06)

Running unit tests ...

[strallc:905147] *** Process received signal ***
[strallc:905147] Signal: Floating point exception (8)
[strallc:905147] Signal code: Invalid floating point operation (7)
[strallc:905147] Failing at address: 0x7fae8ad48120
[strallc:905147] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faef2c42520]
[strallc:905147] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fae8ad48120]
[strallc:905147] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fae8acc8c1a]
[strallc:905147] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fae8ad683e3]
[strallc:905147] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fae8aa64a13]
[strallc:905147] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fae8ab20ce5]
[strallc:905147] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7faedc8b52c3]
[strallc:905147] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7faedc8be7f9]
[strallc:905147] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7faedc85f628]
[strallc:905147] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7faedc862c2d]
[strallc:905147] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7faedc862ea9]
[strallc:905147] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7faef32cbd23]
[strallc:905147] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faef3349b0f]
[strallc:905147] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7faef33593e5]
[strallc:905147] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7faf1534935d]
[strallc:905147] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faf15349585]
[strallc:905147] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55bfd8259960]
[strallc:905147] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faef3fc425b]
[strallc:905147] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faef3fca223]
[strallc:905147] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7faef3fcc133]
[strallc:905147] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faef3fcccf7]
[strallc:905147] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55bfd82568ff]
[strallc:905147] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faef2c29d90]
[strallc:905147] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faef2c29e40]
[strallc:905147] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55bfd8256b05]
[strallc:905147] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 02 06:47 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.36e-06)

Running unit tests ...

[strallc:905159] *** Process received signal ***
[strallc:905159] Signal: Floating point exception (8)
[strallc:905159] Signal code: Invalid floating point operation (7)
[strallc:905159] Failing at address: 0x7fa705f48120
[strallc:905159] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa76de42520]
[strallc:905159] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa705f48120]
[strallc:905159] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa705ec8c1a]
[strallc:905159] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa705f683e3]
[strallc:905159] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa705c64a13]
[strallc:905159] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa705d20ce5]
[strallc:905159] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa757ab52c3]
[strallc:905159] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa757abe7f9]
[strallc:905159] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa757a5f628]
[strallc:905159] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa757a62c2d]
[strallc:905159] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa757a62ea9]
[strallc:905159] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa76f505d23]
[strallc:905159] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa76e990b0f]
[strallc:905159] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa76e9a03e5]
[strallc:905159] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fa7906a9605]
[strallc:905159] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x556fe74947c3]
[strallc:905159] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa76f5c425b]
[strallc:905159] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa76f5ca223]
[strallc:905159] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa76f5cc133]
[strallc:905159] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa76f5cccf7]
[strallc:905159] [20] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x556fe74914cf]
[strallc:905159] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa76de29d90]
[strallc:905159] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa76de29e40]
[strallc:905159] [23] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x556fe74916d5]
[strallc:905159] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 02 06:47 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.49e-06)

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
             time for copying A into supernodes:                0.000065 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000065 s

TachoSolver: Release
====================
[Passed] (0.001 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000305 sec)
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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.00051 sec)
[strallc:905171] *** Process received signal ***
[strallc:905171] Signal: Floating point exception (8)
[strallc:905171] Signal code: Invalid floating point operation (7)
[strallc:905171] Failing at address: 0x7f50bbd48120
[strallc:905171] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5121442520]
[strallc:905171] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f50bbd48120]
[strallc:905171] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f50bbcc8c1a]
[strallc:905171] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f50bbd683e3]
[strallc:905171] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f50bba64a13]
[strallc:905171] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f50bbb20ce5]
[strallc:905171] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f50e2eb52c3]
[strallc:905171] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f50e2ebe7f9]
[strallc:905171] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f50e2e5f628]
[strallc:905171] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f50e2e62c2d]
[strallc:905171] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f50e2e62ea9]
[strallc:905171] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5121b96d23]
[strallc:905171] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5121f90b0f]
[strallc:905171] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5121fa03e5]
[strallc:905171] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f514686e35d]
[strallc:905171] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f514686e585]
[strallc:905171] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55f2b542a0f6]
[strallc:905171] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f512573125b]
[strallc:905171] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5125737223]
[strallc:905171] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5125739133]
[strallc:905171] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5125739cf7]
[strallc:905171] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55f2b540fadf]
[strallc:905171] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5121429d90]
[strallc:905171] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5121429e40]
[strallc:905171] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55f2b540fce5]
[strallc:905171] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 02 06:47 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.53e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000194 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000138 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000188 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000179 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000128 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000122 sec)
[strallc:905183] *** Process received signal ***
[strallc:905183] Signal: Floating point exception (8)
[strallc:905183] Signal code: Invalid floating point operation (7)
[strallc:905183] Failing at address: 0x7fedccb48120
[strallc:905183] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fee2ae42520]
[strallc:905183] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fedccb48120]
[strallc:905183] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fedccac8c1a]
[strallc:905183] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fedccb683e3]
[strallc:905183] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fedcc864a13]
[strallc:905183] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fedcc920ce5]
[strallc:905183] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fee1a8b52c3]
[strallc:905183] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fee1a8be7f9]
[strallc:905183] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fee1a85f628]
[strallc:905183] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fee1a862c2d]
[strallc:905183] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fee1a862ea9]
[strallc:905183] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fee2c196d23]
[strallc:905183] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fee30349b0f]
[strallc:905183] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fee303593e5]
[strallc:905183] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fee575f835d]
[strallc:905183] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fee575f8585]
[strallc:905183] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x556437373e09]
[strallc:905183] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fee5759b25b]
[strallc:905183] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fee575a1223]
[strallc:905183] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fee575a3133]
[strallc:905183] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fee575a3cf7]
[strallc:905183] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x556437368e1f]
[strallc:905183] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fee2ae29d90]
[strallc:905183] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fee2ae29e40]
[strallc:905183] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x556437369025]
[strallc:905183] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 02 06:47 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

[strallc:905195] *** Process received signal ***
[strallc:905195] Signal: Floating point exception (8)
[strallc:905195] Signal code: Invalid floating point operation (7)
[strallc:905195] Failing at address: 0x7f0deb948120
[strallc:905195] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0e49c42520]
[strallc:905195] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0deb948120]
[strallc:905195] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0deb8c8c1a]
[strallc:905195] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0deb9683e3]
[strallc:905195] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0deb664a13]
[strallc:905195] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0deb720ce5]
[strallc:905195] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0e396b52c3]
[strallc:905195] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0e396be7f9]
[strallc:905195] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0e3965f628]
[strallc:905195] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0e39662c2d]
[strallc:905195] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0e39662ea9]
[strallc:905195] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0e4a7ddd23]
[strallc:905195] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0e4af49b0f]
[strallc:905195] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0e4af593e5]
[strallc:905195] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0e7637f35d]
[strallc:905195] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0e7637f585]
[strallc:905195] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55b72c95ae95]
[strallc:905195] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0e4f53125b]
[strallc:905195] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0e4f537223]
[strallc:905195] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0e4f539133]
[strallc:905195] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0e4f539cf7]
[strallc:905195] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b72c950fef]
[strallc:905195] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0e49c29d90]
[strallc:905195] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0e49c29e40]
[strallc:905195] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b72c9511f5]
[strallc:905195] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 02 06:47 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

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
             time for copying A into supernodes:                0.000069 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000122 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000055 s
             total time spent:                                  0.000066 s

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
[Passed] (0.697 sec)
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
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000029 s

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
             time for numeric factorization:                    0.000072 s
             total time spent:                                  0.000090 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000054 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000057 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000092 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000052 s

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
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.000115 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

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
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000071 s
             total time spent:                                  0.000089 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000090 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
[Passed] (0.257 sec)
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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000044 s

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
[Passed] (0.0314 sec)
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
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000019 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000044 s

TachoSolver: Release
====================
[Passed] (0.0261 sec)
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
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000108 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000099 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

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
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for numeric solve:                            0.000040 s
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
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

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
             time for numeric solve:                            0.000023 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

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
[Passed] (0.241 sec)

Total Time: 1.28 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.49 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 02 06:47 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 02 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.87e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000139 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.67e-05 sec)
[strallc:905220] *** Process received signal ***
[strallc:905220] Signal: Floating point exception (8)
[strallc:905220] Signal code: Invalid floating point operation (7)
[strallc:905220] Failing at address: 0x7f03ea348120
[strallc:905220] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0452242520]
[strallc:905220] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f03ea348120]
[strallc:905220] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f03ea2c8c1a]
[strallc:905220] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f03ea3683e3]
[strallc:905220] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f03ea064a13]
[strallc:905220] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f03ea120ce5]
[strallc:905220] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0411eb52c3]
[strallc:905220] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0411ebe7f9]
[strallc:905220] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0411e5f628]
[strallc:905220] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0411e62c2d]
[strallc:905220] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0411e62ea9]
[strallc:905220] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f04528cbd23]
[strallc:905220] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0452949b0f]
[strallc:905220] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f04529593e5]
[strallc:905220] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f047492035d]
[strallc:905220] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0474920585]
[strallc:905220] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55e836636e0b]
[strallc:905220] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f04535c425b]
[strallc:905220] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f04535ca223]
[strallc:905220] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f04535cc133]
[strallc:905220] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f04535cccf7]
[strallc:905220] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e8366202cf]
[strallc:905220] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0452229d90]
[strallc:905220] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0452229e40]
[strallc:905220] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e8366204d5]
[strallc:905220] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 02 06:48 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 02 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.44e-06)

Running unit tests ...

[strallc:905232] *** Process received signal ***
[strallc:905232] Signal: Floating point exception (8)
[strallc:905232] Signal code: Invalid floating point operation (7)
[strallc:905232] Failing at address: 0x7f0fd4348120
[strallc:905232] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f103c242520]
[strallc:905232] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0fd4348120]
[strallc:905232] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0fd42c8c1a]
[strallc:905232] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0fd43683e3]
[strallc:905232] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0fd4064a13]
[strallc:905232] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0fd4120ce5]
[strallc:905232] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1025eb52c3]
[strallc:905232] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1025ebe7f9]
[strallc:905232] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1025e5f628]
[strallc:905232] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1025e62c2d]
[strallc:905232] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1025e62ea9]
[strallc:905232] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f103c996d23]
[strallc:905232] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f103cd90b0f]
[strallc:905232] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f103cda03e5]
[strallc:905232] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f105e9e635d]
[strallc:905232] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f105e9e6585]
[strallc:905232] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x556c31f29d01]
[strallc:905232] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f105e98925b]
[strallc:905232] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f105e98f223]
[strallc:905232] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f105e991133]
[strallc:905232] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f105e991cf7]
[strallc:905232] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x556c31f0692f]
[strallc:905232] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f103c229d90]
[strallc:905232] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f103c229e40]
[strallc:905232] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x556c31f06b35]
[strallc:905232] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 02 06:48 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 02 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

[strallc:905244] *** Process received signal ***
[strallc:905244] Signal: Floating point exception (8)
[strallc:905244] Signal code: Invalid floating point operation (7)
[strallc:905244] Failing at address: 0x7f120b948120
[strallc:905244] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1269c42520]
[strallc:905244] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f120b948120]
[strallc:905244] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f120b8c8c1a]
[strallc:905244] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f120b9683e3]
[strallc:905244] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f120b664a13]
[strallc:905244] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f120b720ce5]
[strallc:905244] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12596b52c3]
[strallc:905244] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12596be7f9]
[strallc:905244] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f125965f628]
[strallc:905244] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1259662c2d]
[strallc:905244] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1259662ea9]
[strallc:905244] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f126af96d23]
[strallc:905244] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f126f149b0f]
[strallc:905244] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f126f1593e5]
[strallc:905244] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f12963c535d]
[strallc:905244] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f12963c5585]
[strallc:905244] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x559372409ad3]
[strallc:905244] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f129636825b]
[strallc:905244] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f129636e223]
[strallc:905244] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1296370133]
[strallc:905244] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1296370cf7]
[strallc:905244] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5593723f81ff]
[strallc:905244] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1269c29d90]
[strallc:905244] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1269c29e40]
[strallc:905244] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5593723f8405]
[strallc:905244] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 02 06:48 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runTachoSolverUnitTests" start time: Dec 02 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 9.1113e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.961e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000075 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000127 s

ExternalInterface:: factorize time 0.000154467
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000062 s
             total time spent:                                  0.000074 s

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
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000415136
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
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000331006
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

ExternalInterface:: analyze time 4.7465e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.249e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000051 s

ExternalInterface:: factorize time 6.3566e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000043 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000024 s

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
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000370389
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000019 s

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

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000338523
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00233 sec)

Total Time: 0.00244 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 02 06:48 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMeshMapUnitTests" start time: Dec 02 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.89e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0357 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00995 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00466 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.0022 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00658 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000173 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.81e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00616 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00617 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00566 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00293 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00677 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00624 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00348 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00671 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.22 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.13 sec)

Total Time: 8.49 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.63 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 02 06:48 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 02 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.6e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (9e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000108 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.7e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000617 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 02 06:48 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 02 06:48 MST
