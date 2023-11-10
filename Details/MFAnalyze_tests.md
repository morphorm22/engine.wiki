Start testing: Nov 10 04:57 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.02e-06)

Running unit tests ...

[strallc:2248151] *** Process received signal ***
[strallc:2248151] Signal: Floating point exception (8)
[strallc:2248151] Signal code: Invalid floating point operation (7)
[strallc:2248151] Failing at address: 0x7f52f3548120
[strallc:2248151] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f52fa042520]
[strallc:2248151] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f52f3548120]
[strallc:2248151] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f52f34c8c1a]
[strallc:2248151] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f52f35683e3]
[strallc:2248151] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f52f3264a13]
[strallc:2248151] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f52f3320ce5]
[strallc:2248151] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f52f50f12c3]
[strallc:2248151] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f52f50fa7f9]
[strallc:2248151] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f52f509b628]
[strallc:2248151] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f52f509ec2d]
[strallc:2248151] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f52f509eea9]
[strallc:2248151] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f52fa6afd23]
[strallc:2248151] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f52fb13948f]
[strallc:2248151] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f52fb148d75]
[strallc:2248151] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f53039cdda5]
[strallc:2248151] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f53039ce285]
[strallc:2248151] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x55a89990b5f6]
[strallc:2248151] [17] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55a89990d00d]
[strallc:2248151] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f52fb1e01cb]
[strallc:2248151] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f52fb1e6183]
[strallc:2248151] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f52fb1e8093]
[strallc:2248151] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f52fb1e8c57]
[strallc:2248151] [22] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55a8998e3b7f]
[strallc:2248151] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f52fa029d90]
[strallc:2248151] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f52fa029e40]
[strallc:2248151] [25] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55a8998e3c75]
[strallc:2248151] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 10 04:57 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runBLASUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.03e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.46e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.39e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (4.97e-06 sec)
[strallc:2248157] *** Process received signal ***
[strallc:2248157] Signal: Floating point exception (8)
[strallc:2248157] Signal code: Invalid floating point operation (7)
[strallc:2248157] Failing at address: 0x7f4357548120
[strallc:2248157] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4366c42520]
[strallc:2248157] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4357548120]
[strallc:2248157] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f43574c8c1a]
[strallc:2248157] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f43575683e3]
[strallc:2248157] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4357264a13]
[strallc:2248157] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4357320ce5]
[strallc:2248157] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f43580f12c3]
[strallc:2248157] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f43580fa7f9]
[strallc:2248157] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f435809b628]
[strallc:2248157] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f435809ec2d]
[strallc:2248157] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f435809eea9]
[strallc:2248157] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4366e86d23]
[strallc:2248157] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f43673c848f]
[strallc:2248157] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f43673d7d75]
[strallc:2248157] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4367f75da5]
[strallc:2248157] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4367f76285]
[strallc:2248157] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x563537a82ca8]
[strallc:2248157] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4367f421cb]
[strallc:2248157] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4367f48183]
[strallc:2248157] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4367f4a093]
[strallc:2248157] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4367f4ac57]
[strallc:2248157] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BLASUnitTests(main+0x4f)[0x563537a809af]
[strallc:2248157] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4366c29d90]
[strallc:2248157] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4366c29e40]
[strallc:2248157] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BLASUnitTests(_start+0x25)[0x563537a80aa5]
[strallc:2248157] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 10 04:57 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElectroThermalUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:2248163] *** Process received signal ***
[strallc:2248163] Signal: Floating point exception (8)
[strallc:2248163] Signal code: Invalid floating point operation (7)
[strallc:2248163] Failing at address: 0x7fc45ab48120
[strallc:2248163] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc461642520]
[strallc:2248163] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc45ab48120]
[strallc:2248163] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc45aac8c1a]
[strallc:2248163] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc45ab683e3]
[strallc:2248163] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc45a864a13]
[strallc:2248163] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc45a920ce5]
[strallc:2248163] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc45c6f12c3]
[strallc:2248163] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc45c6fa7f9]
[strallc:2248163] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc45c69b628]
[strallc:2248163] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc45c69ec2d]
[strallc:2248163] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc45c69eea9]
[strallc:2248163] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc462196d23]
[strallc:2248163] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc46271248f]
[strallc:2248163] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc462721d75]
[strallc:2248163] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc46b135da5]
[strallc:2248163] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc46b136285]
[strallc:2248163] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x561792313712]
[strallc:2248163] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc46b1021cb]
[strallc:2248163] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc46b108183]
[strallc:2248163] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc46b10a093]
[strallc:2248163] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc46b10ac57]
[strallc:2248163] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x56179231144f]
[strallc:2248163] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc461629d90]
[strallc:2248163] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc461629e40]
[strallc:2248163] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x561792311545]
[strallc:2248163] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 10 04:57 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.75e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000288 sec)
[strallc:2248169] *** Process received signal ***
[strallc:2248169] Signal: Floating point exception (8)
[strallc:2248169] Signal code: Invalid floating point operation (7)
[strallc:2248169] Failing at address: 0x7f4be0b48120
[strallc:2248169] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4be7642520]
[strallc:2248169] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4be0b48120]
[strallc:2248169] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4be0ac8c1a]
[strallc:2248169] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4be0b683e3]
[strallc:2248169] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4be0864a13]
[strallc:2248169] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4be0920ce5]
[strallc:2248169] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4be26f12c3]
[strallc:2248169] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4be26fa7f9]
[strallc:2248169] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4be269b628]
[strallc:2248169] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4be269ec2d]
[strallc:2248169] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4be269eea9]
[strallc:2248169] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4be7cafd23]
[strallc:2248169] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4be873448f]
[strallc:2248169] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4be8743d75]
[strallc:2248169] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4bf0fc3da5]
[strallc:2248169] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4bf0fc4285]
[strallc:2248169] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55b4baebbd6e]
[strallc:2248169] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4be87e01cb]
[strallc:2248169] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4be87e6183]
[strallc:2248169] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4be87e8093]
[strallc:2248169] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4be87e8c57]
[strallc:2248169] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55b4baeb78df]
[strallc:2248169] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4be7629d90]
[strallc:2248169] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4be7629e40]
[strallc:2248169] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55b4baeb79d5]
[strallc:2248169] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 10 04:57 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000157 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000112 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.81e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.08e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.61e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.44e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.56e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.54e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.97e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.96e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000167 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (6.45e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.91e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (5.66e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.89e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (5.87e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (5.45e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.93e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (5.47e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (5.32e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.31e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.24e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (5.18e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (0.000234 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (5.33e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (5.27e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (5.24e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.22e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (5.22e-05 sec)

Total Time: 0.00228 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 10 04:57 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000175 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.14e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000135 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00103 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000109 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00103 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (9.79e-05 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.00032 sec)

Total Time: 0.00304 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 10 04:57 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runMaterialBasisUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000279 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (9.21e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (8.11e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (9.14e-05 sec)

Total Time: 0.00064 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 10 04:57 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runReadDataUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.23e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (8.26e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.82e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.12e-05 sec)
[strallc:2248193] *** Process received signal ***
[strallc:2248193] Signal: Floating point exception (8)
[strallc:2248193] Signal code: Invalid floating point operation (7)
[strallc:2248193] Failing at address: 0x7fde40d48120
[strallc:2248193] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fde47842520]
[strallc:2248193] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fde40d48120]
[strallc:2248193] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fde40cc8c1a]
[strallc:2248193] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fde40d683e3]
[strallc:2248193] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fde40a64a13]
[strallc:2248193] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fde40b20ce5]
[strallc:2248193] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fde428f12c3]
[strallc:2248193] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fde428fa7f9]
[strallc:2248193] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fde4289b628]
[strallc:2248193] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fde4289ec2d]
[strallc:2248193] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7fde4289eea9]
[strallc:2248193] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7fde48353d23]
[strallc:2248193] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fde483c848f]
[strallc:2248193] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fde483d7d75]
[strallc:2248193] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fde511cada5]
[strallc:2248193] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fde511cb285]
[strallc:2248193] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5613e6d1b8f7]
[strallc:2248193] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fde511971cb]
[strallc:2248193] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fde5119d183]
[strallc:2248193] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fde5119f093]
[strallc:2248193] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fde5119fc57]
[strallc:2248193] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ReadDataUnitTests(main+0x4f)[0x5613e6d1757f]
[strallc:2248193] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fde47829d90]
[strallc:2248193] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fde47829e40]
[strallc:2248193] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ReadDataUnitTests(_start+0x25)[0x5613e6d17675]
[strallc:2248193] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 10 04:57 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

[strallc:2248199] *** Process received signal ***
[strallc:2248199] Signal: Floating point exception (8)
[strallc:2248199] Signal code: Invalid floating point operation (7)
[strallc:2248199] Failing at address: 0x7f6630148120
[strallc:2248199] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6636c42520]
[strallc:2248199] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6630148120]
[strallc:2248199] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f66300c8c1a]
[strallc:2248199] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f66301683e3]
[strallc:2248199] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f662fe64a13]
[strallc:2248199] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f662ff20ce5]
[strallc:2248199] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6631cf12c3]
[strallc:2248199] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6631cfa7f9]
[strallc:2248199] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6631c9b628]
[strallc:2248199] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6631c9ec2d]
[strallc:2248199] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6631c9eea9]
[strallc:2248199] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f663738ad23]
[strallc:2248199] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6637d0148f]
[strallc:2248199] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6637d10d75]
[strallc:2248199] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6640647da5]
[strallc:2248199] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6640648285]
[strallc:2248199] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x558c0ea4ab84]
[strallc:2248199] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f66404ed1cb]
[strallc:2248199] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f66404f3183]
[strallc:2248199] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f66404f5093]
[strallc:2248199] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f66404f5c57]
[strallc:2248199] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x558c0ea483df]
[strallc:2248199] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6636c29d90]
[strallc:2248199] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6636c29e40]
[strallc:2248199] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x558c0ea484d5]
[strallc:2248199] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 10 04:57 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElementUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.26e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.7e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.11e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.15e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.02e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.44e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.81e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.59e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.01e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.02e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.75e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.93e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.31e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.51e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000186 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000178 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.59e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.98e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.9e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.76e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.87e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000129 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.32e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.17e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.56e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.34e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.53e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.05e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.52e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.21e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.96e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.95e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.38e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.49e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.95e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.15e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.55e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.13e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.07e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.48e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.89e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.39e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.21e-05 sec)
[strallc:2248205] *** Process received signal ***
[strallc:2248205] Signal: Floating point exception (8)
[strallc:2248205] Signal code: Invalid floating point operation (7)
[strallc:2248205] Failing at address: 0x7f0ba4748120
[strallc:2248205] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0bb4042520]
[strallc:2248205] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0ba4748120]
[strallc:2248205] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0ba46c8c1a]
[strallc:2248205] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0ba47683e3]
[strallc:2248205] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0ba4464a13]
[strallc:2248205] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0ba4520ce5]
[strallc:2248205] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0ba5ef12c3]
[strallc:2248205] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0ba5efa7f9]
[strallc:2248205] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0ba5e9b628]
[strallc:2248205] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0ba5e9ec2d]
[strallc:2248205] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0ba5e9eea9]
[strallc:2248205] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0bb4270d23]
[strallc:2248205] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0bb46c248f]
[strallc:2248205] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0bb46d1d75]
[strallc:2248205] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0bb4d7ada5]
[strallc:2248205] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0bb4d7b285]
[strallc:2248205] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56313cfa2788]
[strallc:2248205] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0bb4c201cb]
[strallc:2248205] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0bb4c26183]
[strallc:2248205] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0bb4c28093]
[strallc:2248205] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0bb4c28c57]
[strallc:2248205] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElementUnitTests(main+0x4f)[0x56313cf78e9f]
[strallc:2248205] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0bb4029d90]
[strallc:2248205] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0bb4029e40]
[strallc:2248205] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElementUnitTests(_start+0x25)[0x56313cf78f95]
[strallc:2248205] *** End of error message ***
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
"runElementUnitTests" end time: Nov 10 04:57 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.38e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000439 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000107 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.16e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.1e-05 sec)

Total Time: 0.000719 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 10 04:57 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runTensorNormUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000246 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.55e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.48e-05 sec)

Total Time: 0.000494 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 10 04:57 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 10 04:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.91e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.24e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.03e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.23e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.22e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.38e-06 sec)

Total Time: 0.00011 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 10 04:58 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runThermostaticUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.00016 sec)
[strallc:2248229] *** Process received signal ***
[strallc:2248229] Signal: Floating point exception (8)
[strallc:2248229] Signal code: Invalid floating point operation (7)
[strallc:2248229] Failing at address: 0x7f1413748120
[strallc:2248229] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f141a242520]
[strallc:2248229] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1413748120]
[strallc:2248229] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f14136c8c1a]
[strallc:2248229] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f14137683e3]
[strallc:2248229] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1413464a13]
[strallc:2248229] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1413520ce5]
[strallc:2248229] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f14152f12c3]
[strallc:2248229] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f14152fa7f9]
[strallc:2248229] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f141529b628]
[strallc:2248229] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f141529ec2d]
[strallc:2248229] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f141529eea9]
[strallc:2248229] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f141a996d23]
[strallc:2248229] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f141b32048f]
[strallc:2248229] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f141b32fd75]
[strallc:2248229] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1423c68da5]
[strallc:2248229] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1423c69285]
[strallc:2248229] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x556d74277c58]
[strallc:2248229] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1423b0e1cb]
[strallc:2248229] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1423b14183]
[strallc:2248229] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1423b16093]
[strallc:2248229] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1423b16c57]
[strallc:2248229] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermostaticUnitTests(main+0x4f)[0x556d742671ef]
[strallc:2248229] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f141a229d90]
[strallc:2248229] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f141a229e40]
[strallc:2248229] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermostaticUnitTests(_start+0x25)[0x556d742672e5]
[strallc:2248229] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 10 04:58 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElastostaticUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

Running unit tests ...

[strallc:2248235] *** Process received signal ***
[strallc:2248235] Signal: Floating point exception (8)
[strallc:2248235] Signal code: Invalid floating point operation (7)
[strallc:2248235] Failing at address: 0x7f33b9148120
[strallc:2248235] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f33bfc42520]
[strallc:2248235] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f33b9148120]
[strallc:2248235] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f33b90c8c1a]
[strallc:2248235] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f33b91683e3]
[strallc:2248235] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f33b8e64a13]
[strallc:2248235] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f33b8f20ce5]
[strallc:2248235] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f33bacf12c3]
[strallc:2248235] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f33bacfa7f9]
[strallc:2248235] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f33bac9b628]
[strallc:2248235] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f33bac9ec2d]
[strallc:2248235] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f33bac9eea9]
[strallc:2248235] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f33c0d15d23]
[strallc:2248235] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f33c0d9b48f]
[strallc:2248235] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f33c0daad75]
[strallc:2248235] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f33c97b9da5]
[strallc:2248235] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f33c97ba285]
[strallc:2248235] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56508da23323]
[strallc:2248235] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f33c97861cb]
[strallc:2248235] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f33c978c183]
[strallc:2248235] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f33c978e093]
[strallc:2248235] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f33c978ec57]
[strallc:2248235] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56508da1311f]
[strallc:2248235] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f33bfc29d90]
[strallc:2248235] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f33bfc29e40]
[strallc:2248235] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56508da13215]
[strallc:2248235] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 10 04:58 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.41e-06)

Running unit tests ...

[strallc:2248241] *** Process received signal ***
[strallc:2248241] Signal: Floating point exception (8)
[strallc:2248241] Signal code: Invalid floating point operation (7)
[strallc:2248241] Failing at address: 0x7fcd52f48120
[strallc:2248241] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcd59a42520]
[strallc:2248241] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcd52f48120]
[strallc:2248241] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcd52ec8c1a]
[strallc:2248241] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcd52f683e3]
[strallc:2248241] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcd52c64a13]
[strallc:2248241] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcd52d20ce5]
[strallc:2248241] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcd54af12c3]
[strallc:2248241] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcd54afa7f9]
[strallc:2248241] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcd54a9b628]
[strallc:2248241] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcd54a9ec2d]
[strallc:2248241] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcd54a9eea9]
[strallc:2248241] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcd5a196d23]
[strallc:2248241] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcd5ab6548f]
[strallc:2248241] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcd5ab74d75]
[strallc:2248241] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcd6349dda5]
[strallc:2248241] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcd6349e285]
[strallc:2248241] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f68026f2b3]
[strallc:2248241] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcd5acb91cb]
[strallc:2248241] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcd5acbf183]
[strallc:2248241] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcd5acc1093]
[strallc:2248241] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcd5acc1c57]
[strallc:2248241] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55f68025a95f]
[strallc:2248241] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcd59a29d90]
[strallc:2248241] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcd59a29e40]
[strallc:2248241] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55f68025aa55]
[strallc:2248241] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 10 04:58 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runThermoelasticUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:2248247] *** Process received signal ***
[strallc:2248247] Signal: Floating point exception (8)
[strallc:2248247] Signal code: Invalid floating point operation (7)
[strallc:2248247] Failing at address: 0x7fe54bd48120
[strallc:2248247] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe552842520]
[strallc:2248247] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe54bd48120]
[strallc:2248247] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe54bcc8c1a]
[strallc:2248247] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe54bd683e3]
[strallc:2248247] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe54ba64a13]
[strallc:2248247] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe54bb20ce5]
[strallc:2248247] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe54d8f12c3]
[strallc:2248247] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe54d8fa7f9]
[strallc:2248247] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe54d89b628]
[strallc:2248247] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe54d89ec2d]
[strallc:2248247] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe54d89eea9]
[strallc:2248247] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe552f96d23]
[strallc:2248247] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe55396a48f]
[strallc:2248247] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe553979d75]
[strallc:2248247] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fe55c2a4540]
[strallc:2248247] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5618bd147c89]
[strallc:2248247] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe553ab91cb]
[strallc:2248247] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe553abf183]
[strallc:2248247] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe553ac1093]
[strallc:2248247] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe553ac1c57]
[strallc:2248247] [20] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5618bd14490f]
[strallc:2248247] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe552829d90]
[strallc:2248247] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe552829e40]
[strallc:2248247] [23] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5618bd144a05]
[strallc:2248247] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 10 04:58 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runAugLagStressUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.85e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.25e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.59e-05 sec)
[strallc:2248253] *** Process received signal ***
[strallc:2248253] Signal: Floating point exception (8)
[strallc:2248253] Signal code: Invalid floating point operation (7)
[strallc:2248253] Failing at address: 0x7f1f05548120
[strallc:2248253] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1f0bc42520]
[strallc:2248253] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1f05548120]
[strallc:2248253] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f054c8c1a]
[strallc:2248253] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f055683e3]
[strallc:2248253] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f05264a13]
[strallc:2248253] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f05320ce5]
[strallc:2248253] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1f066f12c3]
[strallc:2248253] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1f066fa7f9]
[strallc:2248253] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1f0669b628]
[strallc:2248253] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1f0669ec2d]
[strallc:2248253] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1f0669eea9]
[strallc:2248253] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1f0c78ad23]
[strallc:2248253] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1f0cd0148f]
[strallc:2248253] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1f0cd10d75]
[strallc:2248253] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1f15d37da5]
[strallc:2248253] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1f15d38285]
[strallc:2248253] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f60e798138]
[strallc:2248253] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1f15d041cb]
[strallc:2248253] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1f15d0a183]
[strallc:2248253] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1f15d0c093]
[strallc:2248253] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1f15d0cc57]
[strallc:2248253] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f60e78e79f]
[strallc:2248253] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1f0bc29d90]
[strallc:2248253] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1f0bc29e40]
[strallc:2248253] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f60e78e895]
[strallc:2248253] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 10 04:58 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElectrostaticsUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:2248259] *** Process received signal ***
[strallc:2248259] Signal: Floating point exception (8)
[strallc:2248259] Signal code: Invalid floating point operation (7)
[strallc:2248259] Failing at address: 0x7fdf7dd48120
[strallc:2248259] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdf84842520]
[strallc:2248259] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdf7dd48120]
[strallc:2248259] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdf7dcc8c1a]
[strallc:2248259] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdf7dd683e3]
[strallc:2248259] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdf7da64a13]
[strallc:2248259] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdf7db20ce5]
[strallc:2248259] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdf7f8f12c3]
[strallc:2248259] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdf7f8fa7f9]
[strallc:2248259] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdf7f89b628]
[strallc:2248259] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdf7f89ec2d]
[strallc:2248259] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdf7f89eea9]
[strallc:2248259] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdf85920d23]
[strallc:2248259] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdf859a648f]
[strallc:2248259] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdf859b5d75]
[strallc:2248259] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdf8e2dfda5]
[strallc:2248259] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdf8e2e0285]
[strallc:2248259] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5591bb94f748]
[strallc:2248259] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdf85ab91cb]
[strallc:2248259] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdf85abf183]
[strallc:2248259] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdf85ac1093]
[strallc:2248259] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdf85ac1c57]
[strallc:2248259] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5591bb94a90f]
[strallc:2248259] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdf84829d90]
[strallc:2248259] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdf84829e40]
[strallc:2248259] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5591bb94aa05]
[strallc:2248259] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 10 04:58 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElectroelasticUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.33e-06)

Running unit tests ...

[strallc:2248265] *** Process received signal ***
[strallc:2248265] Signal: Floating point exception (8)
[strallc:2248265] Signal code: Invalid floating point operation (7)
[strallc:2248265] Failing at address: 0x7f7067948120
[strallc:2248265] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f706e442520]
[strallc:2248265] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7067948120]
[strallc:2248265] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f70678c8c1a]
[strallc:2248265] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f70679683e3]
[strallc:2248265] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7067664a13]
[strallc:2248265] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7067720ce5]
[strallc:2248265] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f70694f12c3]
[strallc:2248265] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f70694fa7f9]
[strallc:2248265] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f706949b628]
[strallc:2248265] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f706949ec2d]
[strallc:2248265] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f706949eea9]
[strallc:2248265] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f706eb96d23]
[strallc:2248265] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f706f52048f]
[strallc:2248265] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f706f52fd75]
[strallc:2248265] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7077e73da5]
[strallc:2248265] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7077e74285]
[strallc:2248265] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55d1c0459ed3]
[strallc:2248265] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7077d191cb]
[strallc:2248265] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7077d1f183]
[strallc:2248265] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7077d21093]
[strallc:2248265] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7077d21c57]
[strallc:2248265] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55d1c0457f5f]
[strallc:2248265] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f706e429d90]
[strallc:2248265] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f706e429e40]
[strallc:2248265] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55d1c0458055]
[strallc:2248265] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 10 04:58 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.38e-06)

Running unit tests ...

[strallc:2248271] *** Process received signal ***
[strallc:2248271] Signal: Floating point exception (8)
[strallc:2248271] Signal code: Invalid floating point operation (7)
[strallc:2248271] Failing at address: 0x7f3ba4348120
[strallc:2248271] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3baae42520]
[strallc:2248271] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3ba4348120]
[strallc:2248271] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3ba42c8c1a]
[strallc:2248271] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3ba43683e3]
[strallc:2248271] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3ba4064a13]
[strallc:2248271] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3ba4120ce5]
[strallc:2248271] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3ba5ef12c3]
[strallc:2248271] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3ba5efa7f9]
[strallc:2248271] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3ba5e9b628]
[strallc:2248271] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3ba5e9ec2d]
[strallc:2248271] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3ba5e9eea9]
[strallc:2248271] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3bab4afd23]
[strallc:2248271] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3babf7848f]
[strallc:2248271] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3babf87d75]
[strallc:2248271] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f3bb481e540]
[strallc:2248271] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55aa100f4562]
[strallc:2248271] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3babfe01cb]
[strallc:2248271] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3babfe6183]
[strallc:2248271] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3babfe8093]
[strallc:2248271] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3babfe8c57]
[strallc:2248271] [20] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55aa100f284f]
[strallc:2248271] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3baae29d90]
[strallc:2248271] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3baae29e40]
[strallc:2248271] [23] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55aa100f2945]
[strallc:2248271] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 10 04:58 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 10 04:58 MST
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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000038 s

TachoSolver: Release
====================
[Passed] (0.000576 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000166 sec)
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
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000004 s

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
[Passed] (0.000148 sec)
[strallc:2248277] *** Process received signal ***
[strallc:2248277] Signal: Floating point exception (8)
[strallc:2248277] Signal code: Invalid floating point operation (7)
[strallc:2248277] Failing at address: 0x7f1bae748120
[strallc:2248277] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1bb4a42520]
[strallc:2248277] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1bae748120]
[strallc:2248277] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1bae6c8c1a]
[strallc:2248277] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1bae7683e3]
[strallc:2248277] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1bae464a13]
[strallc:2248277] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1bae520ce5]
[strallc:2248277] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1baf8f12c3]
[strallc:2248277] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1baf8fa7f9]
[strallc:2248277] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1baf89b628]
[strallc:2248277] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1baf89ec2d]
[strallc:2248277] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1baf89eea9]
[strallc:2248277] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1bb50afd23]
[strallc:2248277] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1bb554048f]
[strallc:2248277] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1bb554fd75]
[strallc:2248277] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1bbefedda5]
[strallc:2248277] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1bbefee285]
[strallc:2248277] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x556cae7b8b56]
[strallc:2248277] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1bb5b511cb]
[strallc:2248277] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1bb5b57183]
[strallc:2248277] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1bb5b59093]
[strallc:2248277] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1bb5b59c57]
[strallc:2248277] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x556cae7aafff]
[strallc:2248277] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1bb4a29d90]
[strallc:2248277] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1bb4a29e40]
[strallc:2248277] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x556cae7ab0f5]
[strallc:2248277] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 10 04:58 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.98e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000635 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.69e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000109 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.29e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.47e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.15e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.08e-05 sec)
[strallc:2248283] *** Process received signal ***
[strallc:2248283] Signal: Floating point exception (8)
[strallc:2248283] Signal code: Invalid floating point operation (7)
[strallc:2248283] Failing at address: 0x7f995a948120
[strallc:2248283] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9961042520]
[strallc:2248283] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f995a948120]
[strallc:2248283] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f995a8c8c1a]
[strallc:2248283] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f995a9683e3]
[strallc:2248283] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f995a664a13]
[strallc:2248283] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f995a720ce5]
[strallc:2248283] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f995baf12c3]
[strallc:2248283] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f995bafa7f9]
[strallc:2248283] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f995ba9b628]
[strallc:2248283] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f995ba9ec2d]
[strallc:2248283] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f995ba9eea9]
[strallc:2248283] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9962196d23]
[strallc:2248283] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f996281a48f]
[strallc:2248283] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9962829d75]
[strallc:2248283] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f996b24bda5]
[strallc:2248283] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f996b24c285]
[strallc:2248283] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5606e64e2c98]
[strallc:2248283] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f996b0f11cb]
[strallc:2248283] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f996b0f7183]
[strallc:2248283] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f996b0f9093]
[strallc:2248283] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f996b0f9c57]
[strallc:2248283] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x5606e64d9e1f]
[strallc:2248283] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9961029d90]
[strallc:2248283] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9961029e40]
[strallc:2248283] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x5606e64d9f15]
[strallc:2248283] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 10 04:58 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.97e-06)

Running unit tests ...

[strallc:2248289] *** Process received signal ***
[strallc:2248289] Signal: Floating point exception (8)
[strallc:2248289] Signal code: Invalid floating point operation (7)
[strallc:2248289] Failing at address: 0x7f81a8748120
[strallc:2248289] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f81aee42520]
[strallc:2248289] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f81a8748120]
[strallc:2248289] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f81a86c8c1a]
[strallc:2248289] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f81a87683e3]
[strallc:2248289] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f81a8464a13]
[strallc:2248289] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f81a8520ce5]
[strallc:2248289] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f81a98f12c3]
[strallc:2248289] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f81a98fa7f9]
[strallc:2248289] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f81a989b628]
[strallc:2248289] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f81a989ec2d]
[strallc:2248289] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f81a989eea9]
[strallc:2248289] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f81af596d23]
[strallc:2248289] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f81aff2048f]
[strallc:2248289] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f81aff2fd75]
[strallc:2248289] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f81b8f0cda5]
[strallc:2248289] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f81b8f0d285]
[strallc:2248289] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x56147537f80f]
[strallc:2248289] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f81b8ed91cb]
[strallc:2248289] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f81b8edf183]
[strallc:2248289] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f81b8ee1093]
[strallc:2248289] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f81b8ee1c57]
[strallc:2248289] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x56147537bd5f]
[strallc:2248289] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f81aee29d90]
[strallc:2248289] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f81aee29e40]
[strallc:2248289] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x56147537be55]
[strallc:2248289] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 10 04:58 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 10 04:58 MST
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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000042 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00826 sec)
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
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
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
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000009 s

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
[Passed] (0.00445 sec)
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
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000143 s
             total time spent:                                  0.000176 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000026 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000044 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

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
[Passed] (0.04 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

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
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000009 s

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
[Passed] (0.00428 sec)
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
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000043 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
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
[Passed] (0.00423 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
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
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.915009e-12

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
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.816955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000020 s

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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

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
             time for numeric solve:                            0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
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
[Passed] (0.0195 sec)

Total Time: 0.0809 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 10 04:58 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.51e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.96e-05 sec)
[strallc:2248301] *** Process received signal ***
[strallc:2248301] Signal: Floating point exception (8)
[strallc:2248301] Signal code: Invalid floating point operation (7)
[strallc:2248301] Failing at address: 0x7feadb548120
[strallc:2248301] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7feae2042520]
[strallc:2248301] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7feadb548120]
[strallc:2248301] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7feadb4c8c1a]
[strallc:2248301] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7feadb5683e3]
[strallc:2248301] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7feadb264a13]
[strallc:2248301] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7feadb320ce5]
[strallc:2248301] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7feadd0f12c3]
[strallc:2248301] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7feadd0fa7f9]
[strallc:2248301] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7feadd09b628]
[strallc:2248301] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7feadd09ec2d]
[strallc:2248301] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7feadd09eea9]
[strallc:2248301] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7feae2b96d23]
[strallc:2248301] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feae311248f]
[strallc:2248301] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feae3121d75]
[strallc:2248301] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7feaebb38da5]
[strallc:2248301] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feaebb39285]
[strallc:2248301] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x563be4aa874b]
[strallc:2248301] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7feaebb051cb]
[strallc:2248301] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7feaebb0b183]
[strallc:2248301] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7feaebb0d093]
[strallc:2248301] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7feaebb0dc57]
[strallc:2248301] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x563be4a9829f]
[strallc:2248301] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7feae2029d90]
[strallc:2248301] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7feae2029e40]
[strallc:2248301] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x563be4a98395]
[strallc:2248301] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 10 04:58 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.16e-06)

Running unit tests ...

[strallc:2248307] *** Process received signal ***
[strallc:2248307] Signal: Floating point exception (8)
[strallc:2248307] Signal code: Invalid floating point operation (7)
[strallc:2248307] Failing at address: 0x7f9d46548120
[strallc:2248307] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9d4d042520]
[strallc:2248307] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9d46548120]
[strallc:2248307] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9d464c8c1a]
[strallc:2248307] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9d465683e3]
[strallc:2248307] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9d46264a13]
[strallc:2248307] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9d46320ce5]
[strallc:2248307] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9d480f12c3]
[strallc:2248307] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9d480fa7f9]
[strallc:2248307] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9d4809b628]
[strallc:2248307] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9d4809ec2d]
[strallc:2248307] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9d4809eea9]
[strallc:2248307] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9d4db96d23]
[strallc:2248307] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9d4e11248f]
[strallc:2248307] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9d4e121d75]
[strallc:2248307] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9d56b44da5]
[strallc:2248307] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9d56b45285]
[strallc:2248307] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55dbf9ebb888]
[strallc:2248307] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9d56b111cb]
[strallc:2248307] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9d56b17183]
[strallc:2248307] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9d56b19093]
[strallc:2248307] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9d56b19c57]
[strallc:2248307] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55dbf9e9daef]
[strallc:2248307] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9d4d029d90]
[strallc:2248307] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9d4d029e40]
[strallc:2248307] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55dbf9e9dbe5]
[strallc:2248307] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 10 04:58 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.65e-06)

Running unit tests ...

[strallc:2248313] *** Process received signal ***
[strallc:2248313] Signal: Floating point exception (8)
[strallc:2248313] Signal code: Invalid floating point operation (7)
[strallc:2248313] Failing at address: 0x7fde7ed48120
[strallc:2248313] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fde85442520]
[strallc:2248313] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fde7ed48120]
[strallc:2248313] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fde7ecc8c1a]
[strallc:2248313] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fde7ed683e3]
[strallc:2248313] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fde7ea64a13]
[strallc:2248313] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-qok5k424wiw6hryg47kx6f3uipkjymuk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fde7eb20ce5]
[strallc:2248313] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fde7fef12c3]
[strallc:2248313] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fde7fefa7f9]
[strallc:2248313] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fde7fe9b628]
[strallc:2248313] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fde7fe9ec2d]
[strallc:2248313] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rpuxxyeonz573e2aabjcomalima3a6pt/lib/libnetcdf.so.19(nc__create+0x19)[0x7fde7fe9eea9]
[strallc:2248313] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libexodus.so.14(ex_create_int+0x83)[0x7fde85f96d23]
[strallc:2248313] [12] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fde86c9148f]
[strallc:2248313] [13] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fde86ca0d75]
[strallc:2248313] [14] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fde8f5deda5]
[strallc:2248313] [15] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fde8f5df285]
[strallc:2248313] [16] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55baa4454033]
[strallc:2248313] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fde86de01cb]
[strallc:2248313] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fde86de6183]
[strallc:2248313] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fde86de8093]
[strallc:2248313] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-w3bcgyniera2o75glm2ighggh2r5rr2f/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fde86de8c57]
[strallc:2248313] [21] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55baa444bbef]
[strallc:2248313] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fde85429d90]
[strallc:2248313] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fde85429e40]
[strallc:2248313] [24] /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55baa444bce5]
[strallc:2248313] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 10 04:58 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runTachoSolverUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.43e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.4837e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.251e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000057 s

ExternalInterface:: factorize time 7.167e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000039 s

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

tacho:: solve time (10) = 0.000195231
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000000 s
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

tacho:: solve time (10) = 0.000153653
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

ExternalInterface:: analyze time 1.0916e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.239e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000040 s

ExternalInterface:: factorize time 5.2797e-05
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.00016645
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000009 s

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
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.0001695
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00102 sec)

Total Time: 0.0011 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.22 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 10 04:58 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4u5m74bwpjs47yp6yo3hf4fyynopa3on/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests
"runMeshMapUnitTests" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.03e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0146 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00635 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00303 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00112 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00526 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.44e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.85e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00349 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00342 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00327 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/MFNT_Morph/analyze/src/Plato_MeshMap.hpp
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.0012 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00381 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00353 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00125 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00368 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.08 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

Total Time: 8.38 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[14254,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.63 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 10 04:58 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-qgrrzgb/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 10 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.3e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.3e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (5e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.3e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000139 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.8e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (4.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2.1e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (5.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.4e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.2e-05 sec)

Total Time: 0.000748 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 10 04:58 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 10 04:58 MST
