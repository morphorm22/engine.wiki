Start testing: Nov 21 05:36 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.14e-06)

Running unit tests ...

[strallc:1679338] *** Process received signal ***
[strallc:1679338] Signal: Floating point exception (8)
[strallc:1679338] Signal code: Invalid floating point operation (7)
[strallc:1679338] Failing at address: 0x7ffb4c348120
[strallc:1679338] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffb52e42520]
[strallc:1679338] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffb4c348120]
[strallc:1679338] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb4c2c8c1a]
[strallc:1679338] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb4c3683e3]
[strallc:1679338] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb4c064a13]
[strallc:1679338] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb4c120ce5]
[strallc:1679338] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb4def12c3]
[strallc:1679338] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb4defa7f9]
[strallc:1679338] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb4de9b628]
[strallc:1679338] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffb4de9ec2d]
[strallc:1679338] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb4de9eea9]
[strallc:1679338] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffb534afd23]
[strallc:1679338] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffb53f7548f]
[strallc:1679338] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffb53f84d75]
[strallc:1679338] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffb5c804da5]
[strallc:1679338] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffb5c805285]
[strallc:1679338] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x55de295345f6]
[strallc:1679338] [17] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55de2953600d]
[strallc:1679338] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffb53fe01cb]
[strallc:1679338] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffb53fe6183]
[strallc:1679338] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffb53fe8093]
[strallc:1679338] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffb53fe8c57]
[strallc:1679338] [22] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55de2950cb7f]
[strallc:1679338] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffb52e29d90]
[strallc:1679338] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffb52e29e40]
[strallc:1679338] [25] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55de2950cc75]
[strallc:1679338] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 21 05:36 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runBLASUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.01e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.37e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.52e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.26e-06 sec)
[strallc:1679344] *** Process received signal ***
[strallc:1679344] Signal: Floating point exception (8)
[strallc:1679344] Signal code: Invalid floating point operation (7)
[strallc:1679344] Failing at address: 0x7fe20fd48120
[strallc:1679344] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe21f442520]
[strallc:1679344] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe20fd48120]
[strallc:1679344] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe20fcc8c1a]
[strallc:1679344] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe20fd683e3]
[strallc:1679344] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe20fa64a13]
[strallc:1679344] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe20fb20ce5]
[strallc:1679344] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe2108f12c3]
[strallc:1679344] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe2108fa7f9]
[strallc:1679344] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe21089b628]
[strallc:1679344] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe21089ec2d]
[strallc:1679344] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe21089eea9]
[strallc:1679344] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe21fa5fd23]
[strallc:1679344] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe22068548f]
[strallc:1679344] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe220694d75]
[strallc:1679344] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe22080cda5]
[strallc:1679344] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe22080d285]
[strallc:1679344] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x564553120ca8]
[strallc:1679344] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe2207d91cb]
[strallc:1679344] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe2207df183]
[strallc:1679344] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe2207e1093]
[strallc:1679344] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe2207e1c57]
[strallc:1679344] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BLASUnitTests(main+0x4f)[0x56455311e9af]
[strallc:1679344] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe21f429d90]
[strallc:1679344] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe21f429e40]
[strallc:1679344] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BLASUnitTests(_start+0x25)[0x56455311eaa5]
[strallc:1679344] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 21 05:36 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElectroThermalUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

[strallc:1679350] *** Process received signal ***
[strallc:1679350] Signal: Floating point exception (8)
[strallc:1679350] Signal code: Invalid floating point operation (7)
[strallc:1679350] Failing at address: 0x7f5209348120
[strallc:1679350] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f520fe42520]
[strallc:1679350] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5209348120]
[strallc:1679350] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f52092c8c1a]
[strallc:1679350] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f52093683e3]
[strallc:1679350] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5209064a13]
[strallc:1679350] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5209120ce5]
[strallc:1679350] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f520aef12c3]
[strallc:1679350] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f520aefa7f9]
[strallc:1679350] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f520ae9b628]
[strallc:1679350] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f520ae9ec2d]
[strallc:1679350] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f520ae9eea9]
[strallc:1679350] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5210596d23]
[strallc:1679350] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5210f0148f]
[strallc:1679350] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5210f10d75]
[strallc:1679350] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5219851da5]
[strallc:1679350] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5219852285]
[strallc:1679350] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55ca8ffbc712]
[strallc:1679350] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f52196f71cb]
[strallc:1679350] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f52196fd183]
[strallc:1679350] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f52196ff093]
[strallc:1679350] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f52196ffc57]
[strallc:1679350] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55ca8ffba44f]
[strallc:1679350] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f520fe29d90]
[strallc:1679350] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f520fe29e40]
[strallc:1679350] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55ca8ffba545]
[strallc:1679350] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 21 05:36 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.9e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000288 sec)
[strallc:1679356] *** Process received signal ***
[strallc:1679356] Signal: Floating point exception (8)
[strallc:1679356] Signal code: Invalid floating point operation (7)
[strallc:1679356] Failing at address: 0x7f27b5148120
[strallc:1679356] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f27bbc42520]
[strallc:1679356] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f27b5148120]
[strallc:1679356] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f27b50c8c1a]
[strallc:1679356] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f27b51683e3]
[strallc:1679356] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f27b4e64a13]
[strallc:1679356] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f27b4f20ce5]
[strallc:1679356] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f27b6cf12c3]
[strallc:1679356] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f27b6cfa7f9]
[strallc:1679356] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f27b6c9b628]
[strallc:1679356] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f27b6c9ec2d]
[strallc:1679356] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f27b6c9eea9]
[strallc:1679356] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f27bc796d23]
[strallc:1679356] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f27c56d048f]
[strallc:1679356] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f27c56dfd75]
[strallc:1679356] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f27c57afda5]
[strallc:1679356] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f27c57b0285]
[strallc:1679356] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x563c2a924d6e]
[strallc:1679356] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f27c577c1cb]
[strallc:1679356] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f27c5782183]
[strallc:1679356] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f27c5784093]
[strallc:1679356] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f27c5784c57]
[strallc:1679356] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x563c2a9208df]
[strallc:1679356] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f27bbc29d90]
[strallc:1679356] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f27bbc29e40]
[strallc:1679356] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x563c2a9209d5]
[strallc:1679356] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 21 05:36 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.96e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000143 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000103 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.42e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.1e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.1e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.92e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.88e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.02e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.95e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.26e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000144 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.44e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.01e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.8e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.97e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.81e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.35e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.87e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.33e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.19e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.09e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (7.46e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.09e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.01e-05 sec)

Total Time: 0.00208 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 21 05:36 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000168 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.06e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000132 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00102 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000108 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00102 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (9.71e-05 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000256 sec)

Total Time: 0.00294 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 21 05:36 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runMaterialBasisUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.94e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000371 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000117 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000108 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000116 sec)

Total Time: 0.000829 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 21 05:36 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runReadDataUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.2e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.92e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.16e-05 sec)
[strallc:1679380] *** Process received signal ***
[strallc:1679380] Signal: Floating point exception (8)
[strallc:1679380] Signal code: Invalid floating point operation (7)
[strallc:1679380] Failing at address: 0x7fb0bcd48120
[strallc:1679380] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb0c3842520]
[strallc:1679380] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb0bcd48120]
[strallc:1679380] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb0bccc8c1a]
[strallc:1679380] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb0bcd683e3]
[strallc:1679380] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb0bca64a13]
[strallc:1679380] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb0bcb20ce5]
[strallc:1679380] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb0be8f12c3]
[strallc:1679380] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb0be8fa7f9]
[strallc:1679380] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb0be89b628]
[strallc:1679380] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb0be89ec2d]
[strallc:1679380] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb0be89eea9]
[strallc:1679380] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb0c3eafd23]
[strallc:1679380] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb0c495848f]
[strallc:1679380] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb0c4967d75]
[strallc:1679380] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb0cd0c2da5]
[strallc:1679380] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb0cd0c3285]
[strallc:1679380] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56479d5738f7]
[strallc:1679380] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb0c49e01cb]
[strallc:1679380] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb0c49e6183]
[strallc:1679380] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb0c49e8093]
[strallc:1679380] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb0c49e8c57]
[strallc:1679380] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ReadDataUnitTests(main+0x4f)[0x56479d56f57f]
[strallc:1679380] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb0c3829d90]
[strallc:1679380] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb0c3829e40]
[strallc:1679380] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ReadDataUnitTests(_start+0x25)[0x56479d56f675]
[strallc:1679380] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 21 05:36 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.05e-06)

Running unit tests ...

[strallc:1679386] *** Process received signal ***
[strallc:1679386] Signal: Floating point exception (8)
[strallc:1679386] Signal code: Invalid floating point operation (7)
[strallc:1679386] Failing at address: 0x7f9b84748120
[strallc:1679386] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9b8b242520]
[strallc:1679386] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9b84748120]
[strallc:1679386] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9b846c8c1a]
[strallc:1679386] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9b847683e3]
[strallc:1679386] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9b84464a13]
[strallc:1679386] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9b84520ce5]
[strallc:1679386] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9b862f12c3]
[strallc:1679386] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9b862fa7f9]
[strallc:1679386] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9b8629b628]
[strallc:1679386] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9b8629ec2d]
[strallc:1679386] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9b8629eea9]
[strallc:1679386] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9b8b8afd23]
[strallc:1679386] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9b8c35848f]
[strallc:1679386] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9b8c367d75]
[strallc:1679386] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9b94bfada5]
[strallc:1679386] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9b94bfb285]
[strallc:1679386] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x5643e7db1b84]
[strallc:1679386] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9b8c3e01cb]
[strallc:1679386] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9b8c3e6183]
[strallc:1679386] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9b8c3e8093]
[strallc:1679386] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9b8c3e8c57]
[strallc:1679386] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x5643e7daf3df]
[strallc:1679386] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9b8b229d90]
[strallc:1679386] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9b8b229e40]
[strallc:1679386] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x5643e7daf4d5]
[strallc:1679386] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 21 05:36 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElementUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.37e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.43e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.12e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.18e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.09e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.33e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.58e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.88e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.05e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.13e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.59e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.04e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.74e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.91e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000184 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000198 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.9e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.28e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.11e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.12e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.01e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000142 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.96e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.46e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.88e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.61e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.3e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.41e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.25e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.16e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.19e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9.08e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.75e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.66e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.08e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.27e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.52e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.43e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.79e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.96e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.66e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.66e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.39e-05 sec)
[strallc:1679392] *** Process received signal ***
[strallc:1679392] Signal: Floating point exception (8)
[strallc:1679392] Signal code: Invalid floating point operation (7)
[strallc:1679392] Failing at address: 0x7f3ca0548120
[strallc:1679392] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3cafe42520]
[strallc:1679392] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3ca0548120]
[strallc:1679392] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3ca04c8c1a]
[strallc:1679392] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3ca05683e3]
[strallc:1679392] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3ca0264a13]
[strallc:1679392] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3ca0320ce5]
[strallc:1679392] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3ca1cf12c3]
[strallc:1679392] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3ca1cfa7f9]
[strallc:1679392] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3ca1c9b628]
[strallc:1679392] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3ca1c9ec2d]
[strallc:1679392] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3ca1c9eea9]
[strallc:1679392] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3cb0070d23]
[strallc:1679392] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3cb04e148f]
[strallc:1679392] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3cb04f0d75]
[strallc:1679392] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3cb0b9eda5]
[strallc:1679392] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3cb0b9f285]
[strallc:1679392] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a3a4de6788]
[strallc:1679392] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3cb0a441cb]
[strallc:1679392] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3cb0a4a183]
[strallc:1679392] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3cb0a4c093]
[strallc:1679392] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3cb0a4cc57]
[strallc:1679392] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElementUnitTests(main+0x4f)[0x55a3a4dbce9f]
[strallc:1679392] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3cafe29d90]
[strallc:1679392] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3cafe29e40]
[strallc:1679392] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElementUnitTests(_start+0x25)[0x55a3a4dbcf95]
[strallc:1679392] *** End of error message ***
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
"runElementUnitTests" end time: Nov 21 05:36 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000473 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000116 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.49e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.15e-05 sec)

Total Time: 0.000769 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 21 05:36 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runTensorNormUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.23e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.00025 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.86e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.84e-05 sec)

Total Time: 0.000505 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 21 05:36 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.65e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.03e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.98e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.19e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.09e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.57e-06 sec)

Total Time: 0.000105 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 21 05:36 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runThermostaticUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.58e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000165 sec)
[strallc:1679416] *** Process received signal ***
[strallc:1679416] Signal: Floating point exception (8)
[strallc:1679416] Signal code: Invalid floating point operation (7)
[strallc:1679416] Failing at address: 0x7efd44d48120
[strallc:1679416] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efd4b842520]
[strallc:1679416] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efd44d48120]
[strallc:1679416] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efd44cc8c1a]
[strallc:1679416] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efd44d683e3]
[strallc:1679416] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efd44a64a13]
[strallc:1679416] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efd44b20ce5]
[strallc:1679416] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efd468f12c3]
[strallc:1679416] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efd468fa7f9]
[strallc:1679416] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efd4689b628]
[strallc:1679416] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efd4689ec2d]
[strallc:1679416] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7efd4689eea9]
[strallc:1679416] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7efd4c396d23]
[strallc:1679416] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efd5529b48f]
[strallc:1679416] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efd552aad75]
[strallc:1679416] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efd5537ada5]
[strallc:1679416] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efd5537b285]
[strallc:1679416] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e3d39b6c58]
[strallc:1679416] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efd553471cb]
[strallc:1679416] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efd5534d183]
[strallc:1679416] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efd5534f093]
[strallc:1679416] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efd5534fc57]
[strallc:1679416] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55e3d39a61ef]
[strallc:1679416] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efd4b829d90]
[strallc:1679416] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efd4b829e40]
[strallc:1679416] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55e3d39a62e5]
[strallc:1679416] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 21 05:36 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElastostaticUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

[strallc:1679422] *** Process received signal ***
[strallc:1679422] Signal: Floating point exception (8)
[strallc:1679422] Signal code: Invalid floating point operation (7)
[strallc:1679422] Failing at address: 0x7f5a0b948120
[strallc:1679422] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5a12442520]
[strallc:1679422] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5a0b948120]
[strallc:1679422] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5a0b8c8c1a]
[strallc:1679422] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5a0b9683e3]
[strallc:1679422] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5a0b664a13]
[strallc:1679422] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5a0b720ce5]
[strallc:1679422] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5a0d4f12c3]
[strallc:1679422] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5a0d4fa7f9]
[strallc:1679422] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5a0d49b628]
[strallc:1679422] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5a0d49ec2d]
[strallc:1679422] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5a0d49eea9]
[strallc:1679422] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5a12b96d23]
[strallc:1679422] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5a1354048f]
[strallc:1679422] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5a1354fd75]
[strallc:1679422] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5a1be81da5]
[strallc:1679422] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5a1be82285]
[strallc:1679422] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5590603bc323]
[strallc:1679422] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5a1bd271cb]
[strallc:1679422] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5a1bd2d183]
[strallc:1679422] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5a1bd2f093]
[strallc:1679422] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5a1bd2fc57]
[strallc:1679422] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5590603ac11f]
[strallc:1679422] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5a12429d90]
[strallc:1679422] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5a12429e40]
[strallc:1679422] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5590603ac215]
[strallc:1679422] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 21 05:36 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:1679428] *** Process received signal ***
[strallc:1679428] Signal: Floating point exception (8)
[strallc:1679428] Signal code: Invalid floating point operation (7)
[strallc:1679428] Failing at address: 0x7fe1a3748120
[strallc:1679428] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe1aa242520]
[strallc:1679428] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe1a3748120]
[strallc:1679428] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe1a36c8c1a]
[strallc:1679428] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe1a37683e3]
[strallc:1679428] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe1a3464a13]
[strallc:1679428] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe1a3520ce5]
[strallc:1679428] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe1a52f12c3]
[strallc:1679428] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe1a52fa7f9]
[strallc:1679428] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe1a529b628]
[strallc:1679428] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe1a529ec2d]
[strallc:1679428] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe1a529eea9]
[strallc:1679428] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe1aa8afd23]
[strallc:1679428] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe1ab33948f]
[strallc:1679428] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe1ab348d75]
[strallc:1679428] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe1b3be0da5]
[strallc:1679428] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe1b3be1285]
[strallc:1679428] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55726e63b2b3]
[strallc:1679428] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe1ab3e01cb]
[strallc:1679428] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe1ab3e6183]
[strallc:1679428] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe1ab3e8093]
[strallc:1679428] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe1ab3e8c57]
[strallc:1679428] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55726e62695f]
[strallc:1679428] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe1aa229d90]
[strallc:1679428] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe1aa229e40]
[strallc:1679428] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55726e626a55]
[strallc:1679428] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 21 05:36 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runThermoelasticUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.05e-06)

Running unit tests ...

[strallc:1679434] *** Process received signal ***
[strallc:1679434] Signal: Floating point exception (8)
[strallc:1679434] Signal code: Invalid floating point operation (7)
[strallc:1679434] Failing at address: 0x7f9aebb48120
[strallc:1679434] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9af2642520]
[strallc:1679434] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9aebb48120]
[strallc:1679434] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9aebac8c1a]
[strallc:1679434] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9aebb683e3]
[strallc:1679434] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9aeb864a13]
[strallc:1679434] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9aeb920ce5]
[strallc:1679434] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9aed6f12c3]
[strallc:1679434] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9aed6fa7f9]
[strallc:1679434] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9aed69b628]
[strallc:1679434] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9aed69ec2d]
[strallc:1679434] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9aed69eea9]
[strallc:1679434] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9af3196d23]
[strallc:1679434] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9af372f48f]
[strallc:1679434] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9af373ed75]
[strallc:1679434] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f9afc14c540]
[strallc:1679434] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5572b9163c89]
[strallc:1679434] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9afc11b1cb]
[strallc:1679434] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9afc121183]
[strallc:1679434] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9afc123093]
[strallc:1679434] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9afc123c57]
[strallc:1679434] [20] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5572b916090f]
[strallc:1679434] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9af2629d90]
[strallc:1679434] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9af2629e40]
[strallc:1679434] [23] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5572b9160a05]
[strallc:1679434] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 21 05:36 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runAugLagStressUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.62e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.63e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.25e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.91e-05 sec)
[strallc:1679440] *** Process received signal ***
[strallc:1679440] Signal: Floating point exception (8)
[strallc:1679440] Signal code: Invalid floating point operation (7)
[strallc:1679440] Failing at address: 0x7fb3ebb48120
[strallc:1679440] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb3f2242520]
[strallc:1679440] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb3ebb48120]
[strallc:1679440] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb3ebac8c1a]
[strallc:1679440] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb3ebb683e3]
[strallc:1679440] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb3eb864a13]
[strallc:1679440] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb3eb920ce5]
[strallc:1679440] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb3eccf12c3]
[strallc:1679440] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb3eccfa7f9]
[strallc:1679440] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb3ecc9b628]
[strallc:1679440] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb3ecc9ec2d]
[strallc:1679440] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb3ecc9eea9]
[strallc:1679440] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb3f2996d23]
[strallc:1679440] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb3f3a3148f]
[strallc:1679440] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb3f3a40d75]
[strallc:1679440] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb3fc2d1da5]
[strallc:1679440] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb3fc2d2285]
[strallc:1679440] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x558f162a8138]
[strallc:1679440] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb3f3ab91cb]
[strallc:1679440] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb3f3abf183]
[strallc:1679440] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb3f3ac1093]
[strallc:1679440] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb3f3ac1c57]
[strallc:1679440] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressUnitTests(main+0x4f)[0x558f1629e79f]
[strallc:1679440] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb3f2229d90]
[strallc:1679440] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb3f2229e40]
[strallc:1679440] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressUnitTests(_start+0x25)[0x558f1629e895]
[strallc:1679440] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 21 05:36 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElectrostaticsUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:1679447] *** Process received signal ***
[strallc:1679447] Signal: Floating point exception (8)
[strallc:1679447] Signal code: Invalid floating point operation (7)
[strallc:1679447] Failing at address: 0x7f124eb48120
[strallc:1679447] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1255642520]
[strallc:1679447] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f124eb48120]
[strallc:1679447] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f124eac8c1a]
[strallc:1679447] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f124eb683e3]
[strallc:1679447] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f124e864a13]
[strallc:1679447] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f124e920ce5]
[strallc:1679447] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12506f12c3]
[strallc:1679447] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12506fa7f9]
[strallc:1679447] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f125069b628]
[strallc:1679447] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f125069ec2d]
[strallc:1679447] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f125069eea9]
[strallc:1679447] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1255d96d23]
[strallc:1679447] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f125674048f]
[strallc:1679447] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f125674fd75]
[strallc:1679447] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f125f089da5]
[strallc:1679447] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f125f08a285]
[strallc:1679447] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fb4b4d2748]
[strallc:1679447] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f125ef2f1cb]
[strallc:1679447] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f125ef35183]
[strallc:1679447] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f125ef37093]
[strallc:1679447] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f125ef37c57]
[strallc:1679447] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55fb4b4cd90f]
[strallc:1679447] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1255629d90]
[strallc:1679447] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1255629e40]
[strallc:1679447] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55fb4b4cda05]
[strallc:1679447] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 21 05:36 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElectroelasticUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

[strallc:1679453] *** Process received signal ***
[strallc:1679453] Signal: Floating point exception (8)
[strallc:1679453] Signal code: Invalid floating point operation (7)
[strallc:1679453] Failing at address: 0x7f63c7d48120
[strallc:1679453] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f63ce842520]
[strallc:1679453] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f63c7d48120]
[strallc:1679453] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f63c7cc8c1a]
[strallc:1679453] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f63c7d683e3]
[strallc:1679453] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f63c7a64a13]
[strallc:1679453] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f63c7b20ce5]
[strallc:1679453] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f63c98f12c3]
[strallc:1679453] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f63c98fa7f9]
[strallc:1679453] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f63c989b628]
[strallc:1679453] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f63c989ec2d]
[strallc:1679453] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f63c989eea9]
[strallc:1679453] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f63cf915d23]
[strallc:1679453] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f63cf99b48f]
[strallc:1679453] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f63cf9aad75]
[strallc:1679453] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f63d83bdda5]
[strallc:1679453] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f63d83be285]
[strallc:1679453] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55dd34950ed3]
[strallc:1679453] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f63d838a1cb]
[strallc:1679453] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f63d8390183]
[strallc:1679453] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f63d8392093]
[strallc:1679453] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f63d8392c57]
[strallc:1679453] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55dd3494ef5f]
[strallc:1679453] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f63ce829d90]
[strallc:1679453] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f63ce829e40]
[strallc:1679453] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55dd3494f055]
[strallc:1679453] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 21 05:36 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-06)

Running unit tests ...

[strallc:1679459] *** Process received signal ***
[strallc:1679459] Signal: Floating point exception (8)
[strallc:1679459] Signal code: Invalid floating point operation (7)
[strallc:1679459] Failing at address: 0x7f6d7f948120
[strallc:1679459] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6d86442520]
[strallc:1679459] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6d7f948120]
[strallc:1679459] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6d7f8c8c1a]
[strallc:1679459] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6d7f9683e3]
[strallc:1679459] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6d7f664a13]
[strallc:1679459] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6d7f720ce5]
[strallc:1679459] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6d814f12c3]
[strallc:1679459] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6d814fa7f9]
[strallc:1679459] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6d8149b628]
[strallc:1679459] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6d8149ec2d]
[strallc:1679459] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6d8149eea9]
[strallc:1679459] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6d86aafd23]
[strallc:1679459] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6d8757848f]
[strallc:1679459] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6d87587d75]
[strallc:1679459] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f6d8fe12540]
[strallc:1679459] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x557882870562]
[strallc:1679459] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6d875e01cb]
[strallc:1679459] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6d875e6183]
[strallc:1679459] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6d875e8093]
[strallc:1679459] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6d875e8c57]
[strallc:1679459] [20] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55788286e84f]
[strallc:1679459] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6d86429d90]
[strallc:1679459] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6d86429e40]
[strallc:1679459] [23] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55788286e945]
[strallc:1679459] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 21 05:36 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.75e-06)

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
             time for copying A into supernodes:                0.000032 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000038 s

TachoSolver: Release
====================
[Passed] (0.000559 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000164 sec)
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
             time for copying A into supernodes:                0.000003 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000004 s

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
[Passed] (0.000147 sec)
[strallc:1679465] *** Process received signal ***
[strallc:1679465] Signal: Floating point exception (8)
[strallc:1679465] Signal code: Invalid floating point operation (7)
[strallc:1679465] Failing at address: 0x7fb213748120
[strallc:1679465] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb219a42520]
[strallc:1679465] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb213748120]
[strallc:1679465] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb2136c8c1a]
[strallc:1679465] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb2137683e3]
[strallc:1679465] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb213464a13]
[strallc:1679465] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb213520ce5]
[strallc:1679465] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb2148f12c3]
[strallc:1679465] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb2148fa7f9]
[strallc:1679465] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb21489b628]
[strallc:1679465] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb21489ec2d]
[strallc:1679465] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb21489eea9]
[strallc:1679465] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb21a0afd23]
[strallc:1679465] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb21ab5848f]
[strallc:1679465] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb21ab67d75]
[strallc:1679465] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb22404fda5]
[strallc:1679465] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb224050285]
[strallc:1679465] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x559fad7f9b56]
[strallc:1679465] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb21abe01cb]
[strallc:1679465] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb21abe6183]
[strallc:1679465] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb21abe8093]
[strallc:1679465] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb21abe8c57]
[strallc:1679465] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x559fad7ebfff]
[strallc:1679465] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb219a29d90]
[strallc:1679465] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb219a29e40]
[strallc:1679465] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x559fad7ec0f5]
[strallc:1679465] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 21 05:36 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 21 05:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.22e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000206 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.89e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000109 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.16e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.38e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.09e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.99e-05 sec)
[strallc:1679472] *** Process received signal ***
[strallc:1679472] Signal: Floating point exception (8)
[strallc:1679472] Signal code: Invalid floating point operation (7)
[strallc:1679472] Failing at address: 0x7f81a1d48120
[strallc:1679472] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f81a8442520]
[strallc:1679472] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f81a1d48120]
[strallc:1679472] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f81a1cc8c1a]
[strallc:1679472] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f81a1d683e3]
[strallc:1679472] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f81a1a64a13]
[strallc:1679472] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f81a1b20ce5]
[strallc:1679472] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f81a2ef12c3]
[strallc:1679472] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f81a2efa7f9]
[strallc:1679472] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f81a2e9b628]
[strallc:1679472] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f81a2e9ec2d]
[strallc:1679472] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f81a2e9eea9]
[strallc:1679472] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f81a8f67d23]
[strallc:1679472] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f81a8fe848f]
[strallc:1679472] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f81a8ff7d75]
[strallc:1679472] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f81b2518da5]
[strallc:1679472] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f81b2519285]
[strallc:1679472] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5635148a6c98]
[strallc:1679472] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f81b24e51cb]
[strallc:1679472] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f81b24eb183]
[strallc:1679472] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f81b24ed093]
[strallc:1679472] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f81b24edc57]
[strallc:1679472] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x56351489de1f]
[strallc:1679472] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f81a8429d90]
[strallc:1679472] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f81a8429e40]
[strallc:1679472] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x56351489df15]
[strallc:1679472] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 21 05:37 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.03e-06)

Running unit tests ...

[strallc:1679479] *** Process received signal ***
[strallc:1679479] Signal: Floating point exception (8)
[strallc:1679479] Signal code: Invalid floating point operation (7)
[strallc:1679479] Failing at address: 0x7f654b148120
[strallc:1679479] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6551842520]
[strallc:1679479] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f654b148120]
[strallc:1679479] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f654b0c8c1a]
[strallc:1679479] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f654b1683e3]
[strallc:1679479] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f654ae64a13]
[strallc:1679479] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f654af20ce5]
[strallc:1679479] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f654c2f12c3]
[strallc:1679479] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f654c2fa7f9]
[strallc:1679479] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f654c29b628]
[strallc:1679479] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f654c29ec2d]
[strallc:1679479] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f654c29eea9]
[strallc:1679479] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6552396d23]
[strallc:1679479] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f655309148f]
[strallc:1679479] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f65530a0d75]
[strallc:1679479] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f655ba5ada5]
[strallc:1679479] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f655ba5b285]
[strallc:1679479] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x555fa4b7980f]
[strallc:1679479] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f65531e01cb]
[strallc:1679479] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f65531e6183]
[strallc:1679479] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f65531e8093]
[strallc:1679479] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f65531e8c57]
[strallc:1679479] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x555fa4b75d5f]
[strallc:1679479] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6551829d90]
[strallc:1679479] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6551829e40]
[strallc:1679479] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x555fa4b75e55]
[strallc:1679479] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 21 05:37 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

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
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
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

TachoSolver: Release
====================
[Passed] (0.0079 sec)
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
             time for copying A into supernodes:                0.000004 s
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
[Passed] (0.00413 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000099 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000083 s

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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000080 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
[Passed] (0.0402 sec)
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
             total time spent:                                  0.000009 s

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
[Passed] (0.00442 sec)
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
             total time spent:                                  0.000009 s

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
[Passed] (0.00415 sec)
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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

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

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
             time for copying A into supernodes:                0.000008 s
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
             time for numeric factorization:                    0.000033 s
             total time spent:                                  0.000040 s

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.245823e-12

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
             time for copying A into supernodes:                0.000008 s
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
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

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
             time for numeric solve:                            0.000006 s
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
[Passed] (0.0191 sec)

Total Time: 0.08 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 21 05:37 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.53e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.01e-05 sec)
[strallc:1679491] *** Process received signal ***
[strallc:1679491] Signal: Floating point exception (8)
[strallc:1679491] Signal code: Invalid floating point operation (7)
[strallc:1679491] Failing at address: 0x7f9bbe148120
[strallc:1679491] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9bc4c42520]
[strallc:1679491] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9bbe148120]
[strallc:1679491] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9bbe0c8c1a]
[strallc:1679491] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9bbe1683e3]
[strallc:1679491] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9bbde64a13]
[strallc:1679491] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9bbdf20ce5]
[strallc:1679491] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9bbfcf12c3]
[strallc:1679491] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9bbfcfa7f9]
[strallc:1679491] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9bbfc9b628]
[strallc:1679491] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9bbfc9ec2d]
[strallc:1679491] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9bbfc9eea9]
[strallc:1679491] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9bc5796d23]
[strallc:1679491] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9bc5d3248f]
[strallc:1679491] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9bc5d41d75]
[strallc:1679491] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9bce764da5]
[strallc:1679491] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9bce765285]
[strallc:1679491] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5635c3c7374b]
[strallc:1679491] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9bce7311cb]
[strallc:1679491] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9bce737183]
[strallc:1679491] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9bce739093]
[strallc:1679491] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9bce739c57]
[strallc:1679491] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5635c3c6329f]
[strallc:1679491] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9bc4c29d90]
[strallc:1679491] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9bc4c29e40]
[strallc:1679491] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5635c3c63395]
[strallc:1679491] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 21 05:37 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.09e-06)

Running unit tests ...

[strallc:1679497] *** Process received signal ***
[strallc:1679497] Signal: Floating point exception (8)
[strallc:1679497] Signal code: Invalid floating point operation (7)
[strallc:1679497] Failing at address: 0x7ff284b48120
[strallc:1679497] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff28b642520]
[strallc:1679497] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff284b48120]
[strallc:1679497] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff284ac8c1a]
[strallc:1679497] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff284b683e3]
[strallc:1679497] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff284864a13]
[strallc:1679497] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff284920ce5]
[strallc:1679497] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff2866f12c3]
[strallc:1679497] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff2866fa7f9]
[strallc:1679497] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff28669b628]
[strallc:1679497] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff28669ec2d]
[strallc:1679497] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff28669eea9]
[strallc:1679497] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff28bd96d23]
[strallc:1679497] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff28c72048f]
[strallc:1679497] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff28c72fd75]
[strallc:1679497] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff29505eda5]
[strallc:1679497] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff29505f285]
[strallc:1679497] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5593162fc888]
[strallc:1679497] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff294f041cb]
[strallc:1679497] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff294f0a183]
[strallc:1679497] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff294f0c093]
[strallc:1679497] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff294f0cc57]
[strallc:1679497] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5593162deaef]
[strallc:1679497] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff28b629d90]
[strallc:1679497] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff28b629e40]
[strallc:1679497] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5593162debe5]
[strallc:1679497] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.22 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 21 05:37 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

[strallc:1679503] *** Process received signal ***
[strallc:1679503] Signal: Floating point exception (8)
[strallc:1679503] Signal code: Invalid floating point operation (7)
[strallc:1679503] Failing at address: 0x7feec1348120
[strallc:1679503] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7feec7a42520]
[strallc:1679503] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7feec1348120]
[strallc:1679503] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7feec12c8c1a]
[strallc:1679503] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7feec13683e3]
[strallc:1679503] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7feec1064a13]
[strallc:1679503] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7feec1120ce5]
[strallc:1679503] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7feec24f12c3]
[strallc:1679503] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7feec24fa7f9]
[strallc:1679503] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7feec249b628]
[strallc:1679503] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7feec249ec2d]
[strallc:1679503] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7feec249eea9]
[strallc:1679503] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libexodus.so.14(ex_create_int+0x83)[0x7feec8596d23]
[strallc:1679503] [12] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feec921948f]
[strallc:1679503] [13] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feec9228d75]
[strallc:1679503] [14] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7feed1b5fda5]
[strallc:1679503] [15] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feed1b60285]
[strallc:1679503] [16] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5582f14bd033]
[strallc:1679503] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7feed1b2c1cb]
[strallc:1679503] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7feed1b32183]
[strallc:1679503] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7feed1b34093]
[strallc:1679503] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-ne37v6gpb5ibzr67uyq3trndms6dkuxb/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7feed1b34c57]
[strallc:1679503] [21] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5582f14b4bef]
[strallc:1679503] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7feec7a29d90]
[strallc:1679503] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7feec7a29e40]
[strallc:1679503] [24] /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5582f14b4ce5]
[strallc:1679503] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 21 05:37 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runTachoSolverUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.06e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.7734e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.364e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000065 s

ExternalInterface:: factorize time 8.2176e-05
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

tacho:: solve time (10) = 0.000216945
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

tacho:: solve time (10) = 0.000164864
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

ExternalInterface:: analyze time 9.175e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.356e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000042 s

ExternalInterface:: factorize time 5.5135e-05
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

tacho:: solve time (10) = 0.000172114
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000008 s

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

tacho:: solve time (10) = 0.00017666
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00109 sec)

Total Time: 0.00117 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 21 05:37 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests
"runMeshMapUnitTests" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0148 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00683 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00283 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00531 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.26e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (4.04e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00359 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00346 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00324 sec)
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00126 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00363 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00345 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /projects/MFNT_Morph/analyze/src/Plato_MeshMap.hpp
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
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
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
 [FAILED]  (0.00131 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00369 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.07 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.37 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[55688,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.63 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 21 05:37 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-k5oleu6/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 21 05:37 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.00012 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (4.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.8e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.9e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.6e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000675 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 21 05:37 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 21 05:37 MST
