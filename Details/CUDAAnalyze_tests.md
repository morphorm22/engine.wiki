Start testing: Dec 03 06:47 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.47e-06)

Running unit tests ...

[strallc:2521466] *** Process received signal ***
[strallc:2521466] Signal: Floating point exception (8)
[strallc:2521466] Signal code: Invalid floating point operation (7)
[strallc:2521466] Failing at address: 0x7f7c83948120
[strallc:2521466] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7ceb842520]
[strallc:2521466] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7c83948120]
[strallc:2521466] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7c838c8c1a]
[strallc:2521466] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7c839683e3]
[strallc:2521466] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7c83664a13]
[strallc:2521466] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7c83720ce5]
[strallc:2521466] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7cd54b52c3]
[strallc:2521466] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7cd54be7f9]
[strallc:2521466] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7cd545f628]
[strallc:2521466] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7cd5462c2d]
[strallc:2521466] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7cd5462ea9]
[strallc:2521466] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7cebf96d23]
[strallc:2521466] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7cec390b0f]
[strallc:2521466] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7cec3a03e5]
[strallc:2521466] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7d0dfcd35d]
[strallc:2521466] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7d0dfcd585]
[strallc:2521466] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_31da006e_251345218createSquareMatrixEv+0xfa)[0x562372f4394a]
[strallc:2521466] [17] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x562372f451bd]
[strallc:2521466] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7d0df7025b]
[strallc:2521466] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7d0df76223]
[strallc:2521466] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7d0df78133]
[strallc:2521466] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7d0df78cf7]
[strallc:2521466] [22] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x562372f0f35f]
[strallc:2521466] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7ceb829d90]
[strallc:2521466] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7ceb829e40]
[strallc:2521466] [25] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x562372f0f565]
[strallc:2521466] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 03 06:47 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runBLASUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.83e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.00019 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.44e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.663 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.25e-05 sec)
[strallc:2521478] *** Process received signal ***
[strallc:2521478] Signal: Floating point exception (8)
[strallc:2521478] Signal code: Invalid floating point operation (7)
[strallc:2521478] Failing at address: 0x7f131fb48120
[strallc:2521478] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f139f842520]
[strallc:2521478] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f131fb48120]
[strallc:2521478] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f131fac8c1a]
[strallc:2521478] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f131fb683e3]
[strallc:2521478] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f131f864a13]
[strallc:2521478] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f131f920ce5]
[strallc:2521478] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f13222b52c3]
[strallc:2521478] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f13222be7f9]
[strallc:2521478] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f132225f628]
[strallc:2521478] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1322262c2d]
[strallc:2521478] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1322262ea9]
[strallc:2521478] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f139fe70d23]
[strallc:2521478] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f13a0390b0f]
[strallc:2521478] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f13a03a03e5]
[strallc:2521478] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f13aa8a735d]
[strallc:2521478] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f13aa8a7585]
[strallc:2521478] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56041be3bda8]
[strallc:2521478] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f13a4bc425b]
[strallc:2521478] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f13a4bca223]
[strallc:2521478] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f13a4bcc133]
[strallc:2521478] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f13a4bcccf7]
[strallc:2521478] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(main+0x4f)[0x56041be3a08f]
[strallc:2521478] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f139f829d90]
[strallc:2521478] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f139f829e40]
[strallc:2521478] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BLASUnitTests(_start+0x25)[0x56041be3a295]
[strallc:2521478] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 03 06:47 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectroThermalUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

[strallc:2521490] *** Process received signal ***
[strallc:2521490] Signal: Floating point exception (8)
[strallc:2521490] Signal code: Invalid floating point operation (7)
[strallc:2521490] Failing at address: 0x7f2b41f48120
[strallc:2521490] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2ba9e42520]
[strallc:2521490] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2b41f48120]
[strallc:2521490] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2b41ec8c1a]
[strallc:2521490] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2b41f683e3]
[strallc:2521490] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2b41c64a13]
[strallc:2521490] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2b41d20ce5]
[strallc:2521490] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2b93ab52c3]
[strallc:2521490] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2b93abe7f9]
[strallc:2521490] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2b93a5f628]
[strallc:2521490] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2b93a62c2d]
[strallc:2521490] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2b93a62ea9]
[strallc:2521490] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2bab4c6d23]
[strallc:2521490] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2baa990b0f]
[strallc:2521490] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2baa9a03e5]
[strallc:2521490] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2bcc64935d]
[strallc:2521490] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2bcc649585]
[strallc:2521490] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5607038dd0a2]
[strallc:2521490] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2bab5c425b]
[strallc:2521490] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2bab5ca223]
[strallc:2521490] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2bab5cc133]
[strallc:2521490] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2bab5cccf7]
[strallc:2521490] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5607038d52ef]
[strallc:2521490] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2ba9e29d90]
[strallc:2521490] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2ba9e29e40]
[strallc:2521490] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5607038d54f5]
[strallc:2521490] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 03 06:47 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000311 sec)
[strallc:2521502] *** Process received signal ***
[strallc:2521502] Signal: Floating point exception (8)
[strallc:2521502] Signal code: Invalid floating point operation (7)
[strallc:2521502] Failing at address: 0x7fe161948120
[strallc:2521502] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe1c9842520]
[strallc:2521502] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe161948120]
[strallc:2521502] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe1618c8c1a]
[strallc:2521502] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe1619683e3]
[strallc:2521502] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe161664a13]
[strallc:2521502] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe161720ce5]
[strallc:2521502] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe1b34b52c3]
[strallc:2521502] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe1b34be7f9]
[strallc:2521502] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe1b345f628]
[strallc:2521502] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe1b3462c2d]
[strallc:2521502] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe1b3462ea9]
[strallc:2521502] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe1c9f96d23]
[strallc:2521502] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe1ca390b0f]
[strallc:2521502] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe1ca3a03e5]
[strallc:2521502] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe1ec00635d]
[strallc:2521502] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe1ec006585]
[strallc:2521502] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x555925ae1408]
[strallc:2521502] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe1ebfa925b]
[strallc:2521502] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe1ebfaf223]
[strallc:2521502] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe1ebfb1133]
[strallc:2521502] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe1ebfb1cf7]
[strallc:2521502] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x555925ad88ff]
[strallc:2521502] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe1c9829d90]
[strallc:2521502] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe1c9829e40]
[strallc:2521502] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x555925ad8b05]
[strallc:2521502] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 03 06:47 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.07e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000173 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000129 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.63e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.54e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.1e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.92e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.93e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.04e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.92e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.86e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.78e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000113 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.65e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.38e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.28e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.43e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.41e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.13e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (4.45e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.14e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.05e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.98e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.97e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.94e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.97e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.96e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.97e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.96e-05 sec)

Total Time: 0.00173 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 03 06:47 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.82e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00038 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (8.14e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000252 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.001 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000164 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000992 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000121 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000447 sec)

Total Time: 0.00363 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.09 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 03 06:47 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMaterialBasisUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.66e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000251 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (6.55e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000146 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000127 sec)

Total Time: 0.000678 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 03 06:47 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runReadDataUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.95e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.38e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (3.21e-05 sec)
[strallc:2521550] *** Process received signal ***
[strallc:2521550] Signal: Floating point exception (8)
[strallc:2521550] Signal code: Invalid floating point operation (7)
[strallc:2521550] Failing at address: 0x7f9f4c148120
[strallc:2521550] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9fb4042520]
[strallc:2521550] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9f4c148120]
[strallc:2521550] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9f4c0c8c1a]
[strallc:2521550] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9f4c1683e3]
[strallc:2521550] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9f4be64a13]
[strallc:2521550] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9f4bf20ce5]
[strallc:2521550] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9f9dcb52c3]
[strallc:2521550] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9f9dcbe7f9]
[strallc:2521550] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9f9dc5f628]
[strallc:2521550] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9f9dc62c2d]
[strallc:2521550] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9f9dc62ea9]
[strallc:2521550] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9fd6733d23]
[strallc:2521550] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9fb5349b0f]
[strallc:2521550] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9fb53593e5]
[strallc:2521550] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f9fd689b35d]
[strallc:2521550] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9fd689b585]
[strallc:2521550] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x561d1cea13c7]
[strallc:2521550] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9fd683e25b]
[strallc:2521550] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9fd6844223]
[strallc:2521550] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9fd6846133]
[strallc:2521550] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9fd6846cf7]
[strallc:2521550] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(main+0x4f)[0x561d1ce9beef]
[strallc:2521550] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9fb4029d90]
[strallc:2521550] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9fb4029e40]
[strallc:2521550] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ReadDataUnitTests(_start+0x25)[0x561d1ce9c0f5]
[strallc:2521550] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 03 06:47 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:2521562] *** Process received signal ***
[strallc:2521562] Signal: Floating point exception (8)
[strallc:2521562] Signal code: Invalid floating point operation (7)
[strallc:2521562] Failing at address: 0x7f9652f48120
[strallc:2521562] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f96bae42520]
[strallc:2521562] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9652f48120]
[strallc:2521562] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9652ec8c1a]
[strallc:2521562] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9652f683e3]
[strallc:2521562] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9652c64a13]
[strallc:2521562] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9652d20ce5]
[strallc:2521562] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f96a4ab52c3]
[strallc:2521562] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f96a4abe7f9]
[strallc:2521562] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f96a4a5f628]
[strallc:2521562] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f96a4a62c2d]
[strallc:2521562] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f96a4a62ea9]
[strallc:2521562] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f96bc505d23]
[strallc:2521562] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f96bb990b0f]
[strallc:2521562] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f96bb9a03e5]
[strallc:2521562] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f96dd6c535d]
[strallc:2521562] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f96dd6c5585]
[strallc:2521562] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x5641b4d1ee74]
[strallc:2521562] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f96bc5c425b]
[strallc:2521562] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f96bc5ca223]
[strallc:2521562] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f96bc5cc133]
[strallc:2521562] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f96bc5cccf7]
[strallc:2521562] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x5641b4d1aeef]
[strallc:2521562] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f96bae29d90]
[strallc:2521562] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f96bae29e40]
[strallc:2521562] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x5641b4d1b0f5]
[strallc:2521562] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 03 06:47 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElementUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.09e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.95e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.43e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000112 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (5.84e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.97e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.71e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.59e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.32e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.56e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.17e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.15e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.79e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.92e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000204 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000176 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.4e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.76e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.88e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.85e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.81e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000138 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.93e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (7.01e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.5e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.99e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (4.22e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.69e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.89e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.17e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.93e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (4.24e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.66e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.14e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.48e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.71e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.23e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.39e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.74e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.21e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.59e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (6.22e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.42e-05 sec)
[strallc:2521574] *** Process received signal ***
[strallc:2521574] Signal: Floating point exception (8)
[strallc:2521574] Signal code: Invalid floating point operation (7)
[strallc:2521574] Failing at address: 0x7fc94c748120
[strallc:2521574] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc9d5c42520]
[strallc:2521574] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc94c748120]
[strallc:2521574] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc94c6c8c1a]
[strallc:2521574] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc94c7683e3]
[strallc:2521574] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc94c464a13]
[strallc:2521574] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc94c520ce5]
[strallc:2521574] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc99e2b52c3]
[strallc:2521574] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc99e2be7f9]
[strallc:2521574] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc99e25f628]
[strallc:2521574] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc99e262c2d]
[strallc:2521574] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc99e262ea9]
[strallc:2521574] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc9d5b96d23]
[strallc:2521574] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc9d6349b0f]
[strallc:2521574] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc9d63593e5]
[strallc:2521574] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc9d6eac35d]
[strallc:2521574] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc9d6eac585]
[strallc:2521574] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55a809616cb1]
[strallc:2521574] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc9d6d1c25b]
[strallc:2521574] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc9d6d22223]
[strallc:2521574] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc9d6d24133]
[strallc:2521574] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc9d6d24cf7]
[strallc:2521574] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(main+0x4f)[0x55a8095db98f]
[strallc:2521574] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc9d5c29d90]
[strallc:2521574] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc9d5c29e40]
[strallc:2521574] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElementUnitTests(_start+0x25)[0x55a8095dbb95]
[strallc:2521574] *** End of error message ***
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
"runElementUnitTests" end time: Dec 03 06:47 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000272 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.81e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.9e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.93e-06 sec)

Total Time: 0.000441 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 03 06:47 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runTensorNormUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000335 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000172 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000156 sec)

Total Time: 0.000752 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 03 06:47 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.75e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.72e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.55e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.47e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.89e-05 sec)

Total Time: 0.000329 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 03 06:47 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermostaticUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000156 sec)
[strallc:2521622] *** Process received signal ***
[strallc:2521622] Signal: Floating point exception (8)
[strallc:2521622] Signal code: Invalid floating point operation (7)
[strallc:2521622] Failing at address: 0x7ff28a548120
[strallc:2521622] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff2f2442520]
[strallc:2521622] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff28a548120]
[strallc:2521622] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff28a4c8c1a]
[strallc:2521622] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff28a5683e3]
[strallc:2521622] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff28a264a13]
[strallc:2521622] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff28a320ce5]
[strallc:2521622] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff2dc0b52c3]
[strallc:2521622] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff2dc0be7f9]
[strallc:2521622] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff2dc05f628]
[strallc:2521622] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff2dc062c2d]
[strallc:2521622] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff2dc062ea9]
[strallc:2521622] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff2f3afed23]
[strallc:2521622] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff2f2f90b0f]
[strallc:2521622] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff2f2fa03e5]
[strallc:2521622] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff314c7b35d]
[strallc:2521622] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff314c7b585]
[strallc:2521622] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ab3ecf4488]
[strallc:2521622] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff2f3bc425b]
[strallc:2521622] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff2f3bca223]
[strallc:2521622] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff2f3bcc133]
[strallc:2521622] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff2f3bcccf7]
[strallc:2521622] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55ab3ece292f]
[strallc:2521622] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff2f2429d90]
[strallc:2521622] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff2f2429e40]
[strallc:2521622] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55ab3ece2b35]
[strallc:2521622] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 03 06:47 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastostaticUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.02e-06)

Running unit tests ...

[strallc:2521634] *** Process received signal ***
[strallc:2521634] Signal: Floating point exception (8)
[strallc:2521634] Signal code: Invalid floating point operation (7)
[strallc:2521634] Failing at address: 0x7f5da2748120
[strallc:2521634] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5e0a642520]
[strallc:2521634] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5da2748120]
[strallc:2521634] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5da26c8c1a]
[strallc:2521634] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5da27683e3]
[strallc:2521634] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5da2464a13]
[strallc:2521634] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5da2520ce5]
[strallc:2521634] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5df42b52c3]
[strallc:2521634] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5df42be7f9]
[strallc:2521634] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5df425f628]
[strallc:2521634] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5df4262c2d]
[strallc:2521634] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5df4262ea9]
[strallc:2521634] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5e0accbd23]
[strallc:2521634] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5e0ad49b0f]
[strallc:2521634] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5e0ad593e5]
[strallc:2521634] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5e2cd8b35d]
[strallc:2521634] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5e2cd8b585]
[strallc:2521634] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5609afb891f3]
[strallc:2521634] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5e0b9c425b]
[strallc:2521634] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5e0b9ca223]
[strallc:2521634] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5e0b9cc133]
[strallc:2521634] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5e0b9cccf7]
[strallc:2521634] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5609afb7713f]
[strallc:2521634] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5e0a629d90]
[strallc:2521634] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5e0a629e40]
[strallc:2521634] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5609afb77345]
[strallc:2521634] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 03 06:47 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.68e-06)

Running unit tests ...

[strallc:2521646] *** Process received signal ***
[strallc:2521646] Signal: Floating point exception (8)
[strallc:2521646] Signal code: Invalid floating point operation (7)
[strallc:2521646] Failing at address: 0x7f9b36d48120
[strallc:2521646] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9b9ec42520]
[strallc:2521646] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9b36d48120]
[strallc:2521646] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9b36cc8c1a]
[strallc:2521646] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9b36d683e3]
[strallc:2521646] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9b36a64a13]
[strallc:2521646] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9b36b20ce5]
[strallc:2521646] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9b888b52c3]
[strallc:2521646] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9b888be7f9]
[strallc:2521646] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9b8885f628]
[strallc:2521646] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9b88862c2d]
[strallc:2521646] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9b88862ea9]
[strallc:2521646] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9b9f396d23]
[strallc:2521646] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9b9f790b0f]
[strallc:2521646] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9b9f7a03e5]
[strallc:2521646] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f9bc142d35d]
[strallc:2521646] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9bc142d585]
[strallc:2521646] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x555c40407863]
[strallc:2521646] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9bc13d025b]
[strallc:2521646] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9bc13d6223]
[strallc:2521646] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9bc13d8133]
[strallc:2521646] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9bc13d8cf7]
[strallc:2521646] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x555c403f3d5f]
[strallc:2521646] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9b9ec29d90]
[strallc:2521646] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9b9ec29e40]
[strallc:2521646] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x555c403f3f65]
[strallc:2521646] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 03 06:47 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermoelasticUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

[strallc:2521658] *** Process received signal ***
[strallc:2521658] Signal: Floating point exception (8)
[strallc:2521658] Signal code: Invalid floating point operation (7)
[strallc:2521658] Failing at address: 0x7f0f97b48120
[strallc:2521658] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0fffa42520]
[strallc:2521658] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0f97b48120]
[strallc:2521658] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0f97ac8c1a]
[strallc:2521658] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0f97b683e3]
[strallc:2521658] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0f97864a13]
[strallc:2521658] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0f97920ce5]
[strallc:2521658] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0fe96b52c3]
[strallc:2521658] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0fe96be7f9]
[strallc:2521658] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0fe965f628]
[strallc:2521658] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0fe9662c2d]
[strallc:2521658] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0fe9662ea9]
[strallc:2521658] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f10005ddd23]
[strallc:2521658] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1000d49b0f]
[strallc:2521658] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1000d593e5]
[strallc:2521658] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f10222e4605]
[strallc:2521658] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55f2cb61f9e4]
[strallc:2521658] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f102215825b]
[strallc:2521658] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f102215e223]
[strallc:2521658] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1022160133]
[strallc:2521658] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1022160cf7]
[strallc:2521658] [20] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55f2cb61b37f]
[strallc:2521658] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0fffa29d90]
[strallc:2521658] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0fffa29e40]
[strallc:2521658] [23] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55f2cb61b585]
[strallc:2521658] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 03 06:47 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runAugLagStressUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.23e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000144 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (7.99e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.57e-05 sec)
[strallc:2521670] *** Process received signal ***
[strallc:2521670] Signal: Floating point exception (8)
[strallc:2521670] Signal code: Invalid floating point operation (7)
[strallc:2521670] Failing at address: 0x7f9451b48120
[strallc:2521670] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f94afe42520]
[strallc:2521670] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9451b48120]
[strallc:2521670] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9451ac8c1a]
[strallc:2521670] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9451b683e3]
[strallc:2521670] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9451864a13]
[strallc:2521670] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9451920ce5]
[strallc:2521670] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f949f8b52c3]
[strallc:2521670] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f949f8be7f9]
[strallc:2521670] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f949f85f628]
[strallc:2521670] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f949f862c2d]
[strallc:2521670] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f949f862ea9]
[strallc:2521670] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f94bb48ad23]
[strallc:2521670] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f94b5749b0f]
[strallc:2521670] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f94b57593e5]
[strallc:2521670] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f94dc6ef35d]
[strallc:2521670] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f94dc6ef585]
[strallc:2521670] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5555ce17280e]
[strallc:2521670] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f94dc55f25b]
[strallc:2521670] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f94dc565223]
[strallc:2521670] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f94dc567133]
[strallc:2521670] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f94dc567cf7]
[strallc:2521670] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(main+0x4f)[0x5555ce160a6f]
[strallc:2521670] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f94afe29d90]
[strallc:2521670] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f94afe29e40]
[strallc:2521670] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressUnitTests(_start+0x25)[0x5555ce160c75]
[strallc:2521670] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 03 06:47 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectrostaticsUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.18e-06)

Running unit tests ...

[strallc:2521682] *** Process received signal ***
[strallc:2521682] Signal: Floating point exception (8)
[strallc:2521682] Signal code: Invalid floating point operation (7)
[strallc:2521682] Failing at address: 0x7f3883148120
[strallc:2521682] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f38eb042520]
[strallc:2521682] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3883148120]
[strallc:2521682] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f38830c8c1a]
[strallc:2521682] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f38831683e3]
[strallc:2521682] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3882e64a13]
[strallc:2521682] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3882f20ce5]
[strallc:2521682] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f38d4cb52c3]
[strallc:2521682] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f38d4cbe7f9]
[strallc:2521682] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f38d4c5f628]
[strallc:2521682] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f38d4c62c2d]
[strallc:2521682] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f38d4c62ea9]
[strallc:2521682] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f38ec705d23]
[strallc:2521682] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f38ebb90b0f]
[strallc:2521682] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f38ebba03e5]
[strallc:2521682] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f390d88e35d]
[strallc:2521682] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f390d88e585]
[strallc:2521682] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56377a7f3b78]
[strallc:2521682] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f38ec7c425b]
[strallc:2521682] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f38ec7ca223]
[strallc:2521682] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f38ec7cc133]
[strallc:2521682] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f38ec7cccf7]
[strallc:2521682] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56377a7edcaf]
[strallc:2521682] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f38eb029d90]
[strallc:2521682] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f38eb029e40]
[strallc:2521682] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56377a7edeb5]
[strallc:2521682] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 03 06:47 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElectroelasticUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.44e-06)

Running unit tests ...

[strallc:2521694] *** Process received signal ***
[strallc:2521694] Signal: Floating point exception (8)
[strallc:2521694] Signal code: Invalid floating point operation (7)
[strallc:2521694] Failing at address: 0x7fb97cf48120
[strallc:2521694] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb9e4e42520]
[strallc:2521694] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb97cf48120]
[strallc:2521694] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb97cec8c1a]
[strallc:2521694] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb97cf683e3]
[strallc:2521694] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb97cc64a13]
[strallc:2521694] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb97cd20ce5]
[strallc:2521694] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb9ceab52c3]
[strallc:2521694] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb9ceabe7f9]
[strallc:2521694] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb9cea5f628]
[strallc:2521694] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb9cea62c2d]
[strallc:2521694] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb9cea62ea9]
[strallc:2521694] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb9e54cbd23]
[strallc:2521694] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb9e5549b0f]
[strallc:2521694] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb9e55593e5]
[strallc:2521694] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fba0758d35d]
[strallc:2521694] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fba0758d585]
[strallc:2521694] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55ba0faf8960]
[strallc:2521694] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb9e61c425b]
[strallc:2521694] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb9e61ca223]
[strallc:2521694] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb9e61cc133]
[strallc:2521694] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb9e61cccf7]
[strallc:2521694] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55ba0faf58ff]
[strallc:2521694] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb9e4e29d90]
[strallc:2521694] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb9e4e29e40]
[strallc:2521694] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55ba0faf5b05]
[strallc:2521694] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 03 06:47 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.16e-06)

Running unit tests ...

[strallc:2521707] *** Process received signal ***
[strallc:2521707] Signal: Floating point exception (8)
[strallc:2521707] Signal code: Invalid floating point operation (7)
[strallc:2521707] Failing at address: 0x7f8fadb48120
[strallc:2521707] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9015a42520]
[strallc:2521707] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8fadb48120]
[strallc:2521707] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8fadac8c1a]
[strallc:2521707] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8fadb683e3]
[strallc:2521707] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8fad864a13]
[strallc:2521707] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8fad920ce5]
[strallc:2521707] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8fff6b52c3]
[strallc:2521707] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8fff6be7f9]
[strallc:2521707] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8fff65f628]
[strallc:2521707] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8fff662c2d]
[strallc:2521707] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8fff662ea9]
[strallc:2521707] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f90160cbd23]
[strallc:2521707] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9016149b0f]
[strallc:2521707] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f90161593e5]
[strallc:2521707] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f9038145605]
[strallc:2521707] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x55bf396dd7c3]
[strallc:2521707] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9016dc425b]
[strallc:2521707] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9016dca223]
[strallc:2521707] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9016dcc133]
[strallc:2521707] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9016dcccf7]
[strallc:2521707] [20] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55bf396da4cf]
[strallc:2521707] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9015a29d90]
[strallc:2521707] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9015a29e40]
[strallc:2521707] [23] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55bf396da6d5]
[strallc:2521707] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 03 06:47 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.38e-06)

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
             time for copying A into supernodes:                0.000068 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000112 s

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
[Passed] (0.000967 sec)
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
             total time spent:                                  0.000015 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000043 s

TachoSolver: Release
====================
[Passed] (0.000519 sec)
[strallc:2521719] *** Process received signal ***
[strallc:2521719] Signal: Floating point exception (8)
[strallc:2521719] Signal code: Invalid floating point operation (7)
[strallc:2521719] Failing at address: 0x7f0317748120
[strallc:2521719] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f037ce42520]
[strallc:2521719] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0317748120]
[strallc:2521719] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f03176c8c1a]
[strallc:2521719] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f03177683e3]
[strallc:2521719] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0317464a13]
[strallc:2521719] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0317520ce5]
[strallc:2521719] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f033e8b52c3]
[strallc:2521719] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f033e8be7f9]
[strallc:2521719] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f033e85f628]
[strallc:2521719] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f033e862c2d]
[strallc:2521719] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f033e862ea9]
[strallc:2521719] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f037d4cbd23]
[strallc:2521719] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f037d549b0f]
[strallc:2521719] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f037d5593e5]
[strallc:2521719] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f03a221335d]
[strallc:2521719] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f03a2213585]
[strallc:2521719] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x562f05bbb0f6]
[strallc:2521719] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f037e1c425b]
[strallc:2521719] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f037e1ca223]
[strallc:2521719] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f037e1cc133]
[strallc:2521719] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f037e1cccf7]
[strallc:2521719] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x562f05ba0adf]
[strallc:2521719] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f037ce29d90]
[strallc:2521719] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f037ce29e40]
[strallc:2521719] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x562f05ba0ce5]
[strallc:2521719] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 03 06:47 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 03 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.45e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000175 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000123 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000178 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000173 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000161 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000126 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000119 sec)
[strallc:2521731] *** Process received signal ***
[strallc:2521731] Signal: Floating point exception (8)
[strallc:2521731] Signal code: Invalid floating point operation (7)
[strallc:2521731] Failing at address: 0x7f6a91348120
[strallc:2521731] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6aef642520]
[strallc:2521731] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6a91348120]
[strallc:2521731] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6a912c8c1a]
[strallc:2521731] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6a913683e3]
[strallc:2521731] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6a91064a13]
[strallc:2521731] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6a91120ce5]
[strallc:2521731] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6adf0b52c3]
[strallc:2521731] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6adf0be7f9]
[strallc:2521731] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6adf05f628]
[strallc:2521731] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6adf062c2d]
[strallc:2521731] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6adf062ea9]
[strallc:2521731] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6af4b96d23]
[strallc:2521731] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6af4f29b0f]
[strallc:2521731] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6af4f393e5]
[strallc:2521731] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6b1be4135d]
[strallc:2521731] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6b1be41585]
[strallc:2521731] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55eca00e8e09]
[strallc:2521731] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6afadc425b]
[strallc:2521731] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6afadca223]
[strallc:2521731] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6afadcc133]
[strallc:2521731] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6afadcccf7]
[strallc:2521731] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55eca00dde1f]
[strallc:2521731] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6aef629d90]
[strallc:2521731] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6aef629e40]
[strallc:2521731] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55eca00de025]
[strallc:2521731] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 03 06:48 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

[strallc:2521743] *** Process received signal ***
[strallc:2521743] Signal: Floating point exception (8)
[strallc:2521743] Signal code: Invalid floating point operation (7)
[strallc:2521743] Failing at address: 0x7f7feb748120
[strallc:2521743] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8049a42520]
[strallc:2521743] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7feb748120]
[strallc:2521743] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7feb6c8c1a]
[strallc:2521743] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7feb7683e3]
[strallc:2521743] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7feb464a13]
[strallc:2521743] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7feb520ce5]
[strallc:2521743] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f80394b52c3]
[strallc:2521743] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f80394be7f9]
[strallc:2521743] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f803945f628]
[strallc:2521743] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8039462c2d]
[strallc:2521743] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8039462ea9]
[strallc:2521743] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f804f305d23]
[strallc:2521743] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f804ad49b0f]
[strallc:2521743] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f804ad593e5]
[strallc:2521743] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f807620c35d]
[strallc:2521743] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f807620c585]
[strallc:2521743] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x558621852e95]
[strallc:2521743] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f804f3c425b]
[strallc:2521743] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f804f3ca223]
[strallc:2521743] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f804f3cc133]
[strallc:2521743] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f804f3cccf7]
[strallc:2521743] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x558621848fef]
[strallc:2521743] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8049a29d90]
[strallc:2521743] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8049a29e40]
[strallc:2521743] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5586218491f5]
[strallc:2521743] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 03 06:48 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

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
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000138 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000058 s
             total time spent:                                  0.000070 s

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
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.694 sec)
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
             total time spent:                                  0.000019 s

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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000019 s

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
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000079 s
             total time spent:                                  0.000102 s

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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000058 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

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
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000100 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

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
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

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
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000075 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000039 s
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
[Passed] (0.239 sec)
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
             time for numeric factorization:                    0.000019 s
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
             total time spent:                                  0.000028 s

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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000019 s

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
[Passed] (0.0259 sec)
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
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000061 s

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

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
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000115 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000115 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000078 s
             total time spent:                                  0.000096 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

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
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000079 s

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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000077 s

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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000108 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000064 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000097 s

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
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000041 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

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
[Passed] (0.264 sec)

Total Time: 1.28 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.47 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 03 06:48 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.44e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000133 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (0.000109 sec)
[strallc:2521767] *** Process received signal ***
[strallc:2521767] Signal: Floating point exception (8)
[strallc:2521767] Signal code: Invalid floating point operation (7)
[strallc:2521767] Failing at address: 0x7fe07ad48120
[strallc:2521767] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe0e2c42520]
[strallc:2521767] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe07ad48120]
[strallc:2521767] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe07acc8c1a]
[strallc:2521767] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe07ad683e3]
[strallc:2521767] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe07aa64a13]
[strallc:2521767] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe07ab20ce5]
[strallc:2521767] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe0cc8b52c3]
[strallc:2521767] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe0cc8be7f9]
[strallc:2521767] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe0cc85f628]
[strallc:2521767] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe0cc862c2d]
[strallc:2521767] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe0cc862ea9]
[strallc:2521767] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe0e37ddd23]
[strallc:2521767] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe0e3f49b0f]
[strallc:2521767] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe0e3f593e5]
[strallc:2521767] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe10550135d]
[strallc:2521767] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe105501585]
[strallc:2521767] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x564e986f3e0b]
[strallc:2521767] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe10537125b]
[strallc:2521767] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe105377223]
[strallc:2521767] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe105379133]
[strallc:2521767] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe105379cf7]
[strallc:2521767] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x564e986dd2cf]
[strallc:2521767] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe0e2c29d90]
[strallc:2521767] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe0e2c29e40]
[strallc:2521767] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x564e986dd4d5]
[strallc:2521767] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 03 06:48 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.31e-06)

Running unit tests ...

[strallc:2521779] *** Process received signal ***
[strallc:2521779] Signal: Floating point exception (8)
[strallc:2521779] Signal code: Invalid floating point operation (7)
[strallc:2521779] Failing at address: 0x7f59de548120
[strallc:2521779] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5a46442520]
[strallc:2521779] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f59de548120]
[strallc:2521779] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f59de4c8c1a]
[strallc:2521779] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f59de5683e3]
[strallc:2521779] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f59de264a13]
[strallc:2521779] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f59de320ce5]
[strallc:2521779] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5a300b52c3]
[strallc:2521779] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5a300be7f9]
[strallc:2521779] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5a3005f628]
[strallc:2521779] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5a30062c2d]
[strallc:2521779] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5a30062ea9]
[strallc:2521779] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5a47b05d23]
[strallc:2521779] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5a46f90b0f]
[strallc:2521779] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5a46fa03e5]
[strallc:2521779] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5a68ca935d]
[strallc:2521779] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5a68ca9585]
[strallc:2521779] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x5568b8f26d01]
[strallc:2521779] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5a47bc425b]
[strallc:2521779] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5a47bca223]
[strallc:2521779] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5a47bcc133]
[strallc:2521779] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5a47bcccf7]
[strallc:2521779] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5568b8f0392f]
[strallc:2521779] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5a46429d90]
[strallc:2521779] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5a46429e40]
[strallc:2521779] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5568b8f03b35]
[strallc:2521779] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 03 06:48 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.25e-06)

Running unit tests ...

[strallc:2521791] *** Process received signal ***
[strallc:2521791] Signal: Floating point exception (8)
[strallc:2521791] Signal code: Invalid floating point operation (7)
[strallc:2521791] Failing at address: 0x7f3725948120
[strallc:2521791] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3783c42520]
[strallc:2521791] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3725948120]
[strallc:2521791] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f37258c8c1a]
[strallc:2521791] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f37259683e3]
[strallc:2521791] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3725664a13]
[strallc:2521791] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-3rmusvi74jdfw62ych6hkxryocnfqqlb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3725720ce5]
[strallc:2521791] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f37736b52c3]
[strallc:2521791] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f37736be7f9]
[strallc:2521791] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f377365f628]
[strallc:2521791] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3773662c2d]
[strallc:2521791] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-f7zj7p4ke34n6tqhtuampouy755f5ujm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3773662ea9]
[strallc:2521791] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3784f96d23]
[strallc:2521791] [12] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3789149b0f]
[strallc:2521791] [13] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f37891593e5]
[strallc:2521791] [14] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f37b039b35d]
[strallc:2521791] [15] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f37b039b585]
[strallc:2521791] [16] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55d79f78cad3]
[strallc:2521791] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f37b033e25b]
[strallc:2521791] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f37b0344223]
[strallc:2521791] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f37b0346133]
[strallc:2521791] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wjbsvgos4ossxz2m3fmmxtl4vkyvbljy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f37b0346cf7]
[strallc:2521791] [21] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55d79f77b1ff]
[strallc:2521791] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3783c29d90]
[strallc:2521791] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3783c29e40]
[strallc:2521791] [24] /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55d79f77b405]
[strallc:2521791] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 03 06:48 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runTachoSolverUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.64e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 8.6948e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 9.506e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000080 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000132 s

ExternalInterface:: factorize time 0.000162832
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000064 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

tacho:: solve time (10) = 0.000442513
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000015 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000024 s

tacho:: solve time (10) = 0.000370544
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

ExternalInterface:: analyze time 7.4306e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.137e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000059 s

ExternalInterface:: factorize time 7.2004e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000028 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000025 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000026 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000026 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000026 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000026 s

tacho:: solve time (10) = 0.000421452
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000011 s
             total time spent:                                  0.000021 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000028 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000026 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000026 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000026 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

tacho:: solve time (10) = 0.000399202
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00263 sec)

Total Time: 0.00272 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.16 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 03 06:48 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests
"runMeshMapUnitTests" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.34e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0119 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00742 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00452 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.0022 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.0065 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000173 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.000107 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00612 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00608 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00553 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00294 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00673 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00618 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00351 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00665 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.213 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.09 sec)

Total Time: 8.42 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.54 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 03 06:48 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qophbjn/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 03 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.6e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000114 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.4e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000612 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 03 06:48 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 03 06:48 MST
