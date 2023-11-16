Start testing: Nov 16 05:34 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 16 05:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.88e-06)

Running unit tests ...

[strallc:2355968] *** Process received signal ***
[strallc:2355968] Signal: Floating point exception (8)
[strallc:2355968] Signal code: Invalid floating point operation (7)
[strallc:2355968] Failing at address: 0x7ff5fdd48120
[strallc:2355968] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff604842520]
[strallc:2355968] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff5fdd48120]
[strallc:2355968] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff5fdcc8c1a]
[strallc:2355968] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff5fdd683e3]
[strallc:2355968] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff5fda64a13]
[strallc:2355968] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff5fdb20ce5]
[strallc:2355968] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff5ff8f12c3]
[strallc:2355968] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff5ff8fa7f9]
[strallc:2355968] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff5ff89b628]
[strallc:2355968] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff5ff89ec2d]
[strallc:2355968] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff5ff89eea9]
[strallc:2355968] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff604f96d23]
[strallc:2355968] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff60594048f]
[strallc:2355968] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff60594fd75]
[strallc:2355968] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff60e290da5]
[strallc:2355968] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff60e291285]
[strallc:2355968] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x55860c5e75f6]
[strallc:2355968] [17] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55860c5e900d]
[strallc:2355968] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff60e1361cb]
[strallc:2355968] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff60e13c183]
[strallc:2355968] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff60e13e093]
[strallc:2355968] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff60e13ec57]
[strallc:2355968] [22] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55860c5bfb7f]
[strallc:2355968] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff604829d90]
[strallc:2355968] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff604829e40]
[strallc:2355968] [25] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55860c5bfc75]
[strallc:2355968] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 16 05:35 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runBLASUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.36e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.29e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.49e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.07e-06 sec)
[strallc:2355974] *** Process received signal ***
[strallc:2355974] Signal: Floating point exception (8)
[strallc:2355974] Signal code: Invalid floating point operation (7)
[strallc:2355974] Failing at address: 0x7f219c748120
[strallc:2355974] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f21abe42520]
[strallc:2355974] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f219c748120]
[strallc:2355974] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f219c6c8c1a]
[strallc:2355974] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f219c7683e3]
[strallc:2355974] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f219c464a13]
[strallc:2355974] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f219c520ce5]
[strallc:2355974] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f219d2f12c3]
[strallc:2355974] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f219d2fa7f9]
[strallc:2355974] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f219d29b628]
[strallc:2355974] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f219d29ec2d]
[strallc:2355974] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f219d29eea9]
[strallc:2355974] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f21ac44ed23]
[strallc:2355974] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f21ad02248f]
[strallc:2355974] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f21ad031d75]
[strallc:2355974] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f21ad101da5]
[strallc:2355974] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f21ad102285]
[strallc:2355974] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5638fd090ca8]
[strallc:2355974] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f21ad0ce1cb]
[strallc:2355974] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f21ad0d4183]
[strallc:2355974] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f21ad0d6093]
[strallc:2355974] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f21ad0d6c57]
[strallc:2355974] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BLASUnitTests(main+0x4f)[0x5638fd08e9af]
[strallc:2355974] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f21abe29d90]
[strallc:2355974] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f21abe29e40]
[strallc:2355974] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BLASUnitTests(_start+0x25)[0x5638fd08eaa5]
[strallc:2355974] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 16 05:35 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElectroThermalUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-06)

Running unit tests ...

[strallc:2355980] *** Process received signal ***
[strallc:2355980] Signal: Floating point exception (8)
[strallc:2355980] Signal code: Invalid floating point operation (7)
[strallc:2355980] Failing at address: 0x7fa9bf948120
[strallc:2355980] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa9c6442520]
[strallc:2355980] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa9bf948120]
[strallc:2355980] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa9bf8c8c1a]
[strallc:2355980] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa9bf9683e3]
[strallc:2355980] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa9bf664a13]
[strallc:2355980] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa9bf720ce5]
[strallc:2355980] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa9c14f12c3]
[strallc:2355980] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa9c14fa7f9]
[strallc:2355980] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa9c149b628]
[strallc:2355980] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa9c149ec2d]
[strallc:2355980] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa9c149eea9]
[strallc:2355980] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa9c7523d23]
[strallc:2355980] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa9c75a948f]
[strallc:2355980] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa9c75b8d75]
[strallc:2355980] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa9cfee0da5]
[strallc:2355980] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa9cfee1285]
[strallc:2355980] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x558c026ab712]
[strallc:2355980] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa9c76b91cb]
[strallc:2355980] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa9c76bf183]
[strallc:2355980] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa9c76c1093]
[strallc:2355980] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa9c76c1c57]
[strallc:2355980] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x558c026a944f]
[strallc:2355980] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa9c6429d90]
[strallc:2355980] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa9c6429e40]
[strallc:2355980] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x558c026a9545]
[strallc:2355980] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 16 05:35 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.49e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000305 sec)
[strallc:2355986] *** Process received signal ***
[strallc:2355986] Signal: Floating point exception (8)
[strallc:2355986] Signal code: Invalid floating point operation (7)
[strallc:2355986] Failing at address: 0x7f07a0948120
[strallc:2355986] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f07a7442520]
[strallc:2355986] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f07a0948120]
[strallc:2355986] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f07a08c8c1a]
[strallc:2355986] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f07a09683e3]
[strallc:2355986] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f07a0664a13]
[strallc:2355986] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f07a0720ce5]
[strallc:2355986] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f07a24f12c3]
[strallc:2355986] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f07a24fa7f9]
[strallc:2355986] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f07a249b628]
[strallc:2355986] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f07a249ec2d]
[strallc:2355986] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f07a249eea9]
[strallc:2355986] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f07a7aafd23]
[strallc:2355986] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f07a857848f]
[strallc:2355986] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f07a8587d75]
[strallc:2355986] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f07b0e26da5]
[strallc:2355986] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f07b0e27285]
[strallc:2355986] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x563ddbca8d6e]
[strallc:2355986] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f07a85e01cb]
[strallc:2355986] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f07a85e6183]
[strallc:2355986] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f07a85e8093]
[strallc:2355986] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f07a85e8c57]
[strallc:2355986] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x563ddbca48df]
[strallc:2355986] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f07a7429d90]
[strallc:2355986] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f07a7429e40]
[strallc:2355986] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x563ddbca49d5]
[strallc:2355986] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 16 05:35 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.73e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000164 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000125 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.24e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.91e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.19e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.93e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.94e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.08e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.05e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.56e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.73e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000195 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.5e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.92e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.61e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.87e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.86e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.37e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.92e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.33e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.64e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.15e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.14e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.09e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.03e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)

Total Time: 0.00246 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 16 05:35 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000184 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.28e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000151 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00115 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000122 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00126 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000113 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000286 sec)

Total Time: 0.00341 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 16 05:35 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runMaterialBasisUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.87e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000462 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000111 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000104 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.000944 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 16 05:35 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runReadDataUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.05e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.64e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.09e-05 sec)
[strallc:2356010] *** Process received signal ***
[strallc:2356010] Signal: Floating point exception (8)
[strallc:2356010] Signal code: Invalid floating point operation (7)
[strallc:2356010] Failing at address: 0x7f6c89948120
[strallc:2356010] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6c90442520]
[strallc:2356010] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6c89948120]
[strallc:2356010] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6c898c8c1a]
[strallc:2356010] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6c899683e3]
[strallc:2356010] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6c89664a13]
[strallc:2356010] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6c89720ce5]
[strallc:2356010] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6c8b4f12c3]
[strallc:2356010] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6c8b4fa7f9]
[strallc:2356010] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6c8b49b628]
[strallc:2356010] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6c8b49ec2d]
[strallc:2356010] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6c8b49eea9]
[strallc:2356010] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6c90f96d23]
[strallc:2356010] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6c99ca948f]
[strallc:2356010] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6c99cb8d75]
[strallc:2356010] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6c99e30da5]
[strallc:2356010] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6c99e31285]
[strallc:2356010] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5618434228f7]
[strallc:2356010] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6c99dfd1cb]
[strallc:2356010] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6c99e03183]
[strallc:2356010] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6c99e05093]
[strallc:2356010] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6c99e05c57]
[strallc:2356010] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ReadDataUnitTests(main+0x4f)[0x56184341e57f]
[strallc:2356010] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6c90429d90]
[strallc:2356010] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6c90429e40]
[strallc:2356010] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ReadDataUnitTests(_start+0x25)[0x56184341e675]
[strallc:2356010] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 16 05:35 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

[strallc:2356016] *** Process received signal ***
[strallc:2356016] Signal: Floating point exception (8)
[strallc:2356016] Signal code: Invalid floating point operation (7)
[strallc:2356016] Failing at address: 0x7f18f1b48120
[strallc:2356016] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f18f8642520]
[strallc:2356016] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f18f1b48120]
[strallc:2356016] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f18f1ac8c1a]
[strallc:2356016] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f18f1b683e3]
[strallc:2356016] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f18f1864a13]
[strallc:2356016] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f18f1920ce5]
[strallc:2356016] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f18f36f12c3]
[strallc:2356016] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f18f36fa7f9]
[strallc:2356016] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f18f369b628]
[strallc:2356016] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f18f369ec2d]
[strallc:2356016] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f18f369eea9]
[strallc:2356016] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f18f9173d23]
[strallc:2356016] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f18f91e848f]
[strallc:2356016] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f18f91f7d75]
[strallc:2356016] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1902128da5]
[strallc:2356016] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1902129285]
[strallc:2356016] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x55579c1e5b84]
[strallc:2356016] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f19020f51cb]
[strallc:2356016] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f19020fb183]
[strallc:2356016] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f19020fd093]
[strallc:2356016] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f19020fdc57]
[strallc:2356016] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55579c1e33df]
[strallc:2356016] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f18f8629d90]
[strallc:2356016] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f18f8629e40]
[strallc:2356016] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55579c1e34d5]
[strallc:2356016] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 16 05:35 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElementUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.4e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (4.07e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.36e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.96e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.15e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.56e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.92e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.29e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.16e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.47e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.77e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.43e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.94e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.18e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000192 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000208 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.67e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.47e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.26e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.09e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.22e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000151 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (6.35e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.65e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.04e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.9e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.36e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.42e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.05e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.25e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.29e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9.86e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.91e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.68e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.39e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.85e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.78e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.27e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.97e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.7e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.24e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.75e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (7.37e-05 sec)
[strallc:2356022] *** Process received signal ***
[strallc:2356022] Signal: Floating point exception (8)
[strallc:2356022] Signal code: Invalid floating point operation (7)
[strallc:2356022] Failing at address: 0x7f02c2948120
[strallc:2356022] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f02d2242520]
[strallc:2356022] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f02c2948120]
[strallc:2356022] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f02c28c8c1a]
[strallc:2356022] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f02c29683e3]
[strallc:2356022] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f02c2664a13]
[strallc:2356022] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f02c2720ce5]
[strallc:2356022] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f02c40f12c3]
[strallc:2356022] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f02c40fa7f9]
[strallc:2356022] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f02c409b628]
[strallc:2356022] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f02c409ec2d]
[strallc:2356022] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f02c409eea9]
[strallc:2356022] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f02d28afd23]
[strallc:2356022] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f02d2d9c48f]
[strallc:2356022] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f02d2dabd75]
[strallc:2356022] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f02d304ada5]
[strallc:2356022] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f02d304b285]
[strallc:2356022] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5601afe63788]
[strallc:2356022] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f02d2ef01cb]
[strallc:2356022] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f02d2ef6183]
[strallc:2356022] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f02d2ef8093]
[strallc:2356022] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f02d2ef8c57]
[strallc:2356022] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElementUnitTests(main+0x4f)[0x5601afe39e9f]
[strallc:2356022] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f02d2229d90]
[strallc:2356022] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f02d2229e40]
[strallc:2356022] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElementUnitTests(_start+0x25)[0x5601afe39f95]
[strallc:2356022] *** End of error message ***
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
"runElementUnitTests" end time: Nov 16 05:35 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000446 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000109 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.32e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.09e-05 sec)

Total Time: 0.00073 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 16 05:35 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runTensorNormUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000249 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.63e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.58e-05 sec)

Total Time: 0.000502 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 16 05:35 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.13e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.93e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.98e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.13e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.3e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.84e-06 sec)

Total Time: 0.000112 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 16 05:35 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runThermostaticUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.97e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000158 sec)
[strallc:2356046] *** Process received signal ***
[strallc:2356046] Signal: Floating point exception (8)
[strallc:2356046] Signal code: Invalid floating point operation (7)
[strallc:2356046] Failing at address: 0x7f9013148120
[strallc:2356046] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9019c42520]
[strallc:2356046] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9013148120]
[strallc:2356046] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f90130c8c1a]
[strallc:2356046] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f90131683e3]
[strallc:2356046] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9012e64a13]
[strallc:2356046] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9012f20ce5]
[strallc:2356046] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9014cf12c3]
[strallc:2356046] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9014cfa7f9]
[strallc:2356046] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9014c9b628]
[strallc:2356046] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9014c9ec2d]
[strallc:2356046] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9014c9eea9]
[strallc:2356046] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f901a796d23]
[strallc:2356046] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f901ad3248f]
[strallc:2356046] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f901ad41d75]
[strallc:2356046] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f902376eda5]
[strallc:2356046] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f902376f285]
[strallc:2356046] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b2bdc47c58]
[strallc:2356046] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f902373b1cb]
[strallc:2356046] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9023741183]
[strallc:2356046] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9023743093]
[strallc:2356046] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9023743c57]
[strallc:2356046] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55b2bdc371ef]
[strallc:2356046] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9019c29d90]
[strallc:2356046] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9019c29e40]
[strallc:2356046] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55b2bdc372e5]
[strallc:2356046] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 16 05:35 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElastostaticUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.23e-06)

Running unit tests ...

[strallc:2356052] *** Process received signal ***
[strallc:2356052] Signal: Floating point exception (8)
[strallc:2356052] Signal code: Invalid floating point operation (7)
[strallc:2356052] Failing at address: 0x7f370b948120
[strallc:2356052] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3712442520]
[strallc:2356052] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f370b948120]
[strallc:2356052] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f370b8c8c1a]
[strallc:2356052] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f370b9683e3]
[strallc:2356052] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f370b664a13]
[strallc:2356052] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f370b720ce5]
[strallc:2356052] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f370d4f12c3]
[strallc:2356052] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f370d4fa7f9]
[strallc:2356052] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f370d49b628]
[strallc:2356052] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f370d49ec2d]
[strallc:2356052] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f370d49eea9]
[strallc:2356052] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3712b96d23]
[strallc:2356052] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f371354048f]
[strallc:2356052] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f371354fd75]
[strallc:2356052] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f371be7fda5]
[strallc:2356052] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f371be80285]
[strallc:2356052] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55ca28a7b323]
[strallc:2356052] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f371bd251cb]
[strallc:2356052] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f371bd2b183]
[strallc:2356052] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f371bd2d093]
[strallc:2356052] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f371bd2dc57]
[strallc:2356052] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55ca28a6b11f]
[strallc:2356052] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3712429d90]
[strallc:2356052] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3712429e40]
[strallc:2356052] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55ca28a6b215]
[strallc:2356052] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 16 05:35 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

[strallc:2356058] *** Process received signal ***
[strallc:2356058] Signal: Floating point exception (8)
[strallc:2356058] Signal code: Invalid floating point operation (7)
[strallc:2356058] Failing at address: 0x7fa2ab948120
[strallc:2356058] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa2b2442520]
[strallc:2356058] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa2ab948120]
[strallc:2356058] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa2ab8c8c1a]
[strallc:2356058] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa2ab9683e3]
[strallc:2356058] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa2ab664a13]
[strallc:2356058] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa2ab720ce5]
[strallc:2356058] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa2ad4f12c3]
[strallc:2356058] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa2ad4fa7f9]
[strallc:2356058] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa2ad49b628]
[strallc:2356058] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa2ad49ec2d]
[strallc:2356058] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa2ad49eea9]
[strallc:2356058] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa2b3534d23]
[strallc:2356058] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa2b35a948f]
[strallc:2356058] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa2b35b8d75]
[strallc:2356058] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa2bbef4da5]
[strallc:2356058] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa2bbef5285]
[strallc:2356058] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55de393302b3]
[strallc:2356058] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa2b36b91cb]
[strallc:2356058] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa2b36bf183]
[strallc:2356058] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa2b36c1093]
[strallc:2356058] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa2b36c1c57]
[strallc:2356058] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55de3931b95f]
[strallc:2356058] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa2b2429d90]
[strallc:2356058] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa2b2429e40]
[strallc:2356058] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55de3931ba55]
[strallc:2356058] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 16 05:35 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runThermoelasticUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.83e-06)

Running unit tests ...

[strallc:2356064] *** Process received signal ***
[strallc:2356064] Signal: Floating point exception (8)
[strallc:2356064] Signal code: Invalid floating point operation (7)
[strallc:2356064] Failing at address: 0x7f9156148120
[strallc:2356064] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f915cc42520]
[strallc:2356064] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9156148120]
[strallc:2356064] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f91560c8c1a]
[strallc:2356064] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f91561683e3]
[strallc:2356064] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9155e64a13]
[strallc:2356064] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9155f20ce5]
[strallc:2356064] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9157cf12c3]
[strallc:2356064] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9157cfa7f9]
[strallc:2356064] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9157c9b628]
[strallc:2356064] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9157c9ec2d]
[strallc:2356064] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9157c9eea9]
[strallc:2356064] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f915d773d23]
[strallc:2356064] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f915d7e848f]
[strallc:2356064] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f915d7f7d75]
[strallc:2356064] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f9166713540]
[strallc:2356064] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5604ea2adc89]
[strallc:2356064] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f91666e21cb]
[strallc:2356064] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f91666e8183]
[strallc:2356064] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f91666ea093]
[strallc:2356064] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f91666eac57]
[strallc:2356064] [20] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5604ea2aa90f]
[strallc:2356064] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f915cc29d90]
[strallc:2356064] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f915cc29e40]
[strallc:2356064] [23] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5604ea2aaa05]
[strallc:2356064] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 16 05:35 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runAugLagStressUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.78e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.85e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.06e-05 sec)
[strallc:2356070] *** Process received signal ***
[strallc:2356070] Signal: Floating point exception (8)
[strallc:2356070] Signal code: Invalid floating point operation (7)
[strallc:2356070] Failing at address: 0x7f3fb3148120
[strallc:2356070] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3fb9842520]
[strallc:2356070] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3fb3148120]
[strallc:2356070] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3fb30c8c1a]
[strallc:2356070] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3fb31683e3]
[strallc:2356070] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3fb2e64a13]
[strallc:2356070] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3fb2f20ce5]
[strallc:2356070] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3fb42f12c3]
[strallc:2356070] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3fb42fa7f9]
[strallc:2356070] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3fb429b628]
[strallc:2356070] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3fb429ec2d]
[strallc:2356070] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3fb429eea9]
[strallc:2356070] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3fba38ad23]
[strallc:2356070] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3fba90148f]
[strallc:2356070] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3fba910d75]
[strallc:2356070] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3fc393ada5]
[strallc:2356070] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3fc393b285]
[strallc:2356070] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x560d6ded2138]
[strallc:2356070] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3fc39071cb]
[strallc:2356070] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3fc390d183]
[strallc:2356070] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3fc390f093]
[strallc:2356070] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3fc390fc57]
[strallc:2356070] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressUnitTests(main+0x4f)[0x560d6dec879f]
[strallc:2356070] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3fb9829d90]
[strallc:2356070] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3fb9829e40]
[strallc:2356070] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressUnitTests(_start+0x25)[0x560d6dec8895]
[strallc:2356070] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 16 05:35 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElectrostaticsUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:2356076] *** Process received signal ***
[strallc:2356076] Signal: Floating point exception (8)
[strallc:2356076] Signal code: Invalid floating point operation (7)
[strallc:2356076] Failing at address: 0x7f2c40548120
[strallc:2356076] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2c47042520]
[strallc:2356076] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c40548120]
[strallc:2356076] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c404c8c1a]
[strallc:2356076] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c405683e3]
[strallc:2356076] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c40264a13]
[strallc:2356076] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c40320ce5]
[strallc:2356076] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c420f12c3]
[strallc:2356076] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c420fa7f9]
[strallc:2356076] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c4209b628]
[strallc:2356076] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c4209ec2d]
[strallc:2356076] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c4209eea9]
[strallc:2356076] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2c47b96d23]
[strallc:2356076] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2c50ad348f]
[strallc:2356076] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2c50ae2d75]
[strallc:2356076] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2c50bb2da5]
[strallc:2356076] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2c50bb3285]
[strallc:2356076] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561dced98748]
[strallc:2356076] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2c50b7f1cb]
[strallc:2356076] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2c50b85183]
[strallc:2356076] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2c50b87093]
[strallc:2356076] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2c50b87c57]
[strallc:2356076] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x561dced9390f]
[strallc:2356076] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2c47029d90]
[strallc:2356076] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2c47029e40]
[strallc:2356076] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x561dced93a05]
[strallc:2356076] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 16 05:35 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElectroelasticUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.03e-06)

Running unit tests ...

[strallc:2356082] *** Process received signal ***
[strallc:2356082] Signal: Floating point exception (8)
[strallc:2356082] Signal code: Invalid floating point operation (7)
[strallc:2356082] Failing at address: 0x7fbbb8f48120
[strallc:2356082] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbbbfa42520]
[strallc:2356082] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbbb8f48120]
[strallc:2356082] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbbb8ec8c1a]
[strallc:2356082] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbbb8f683e3]
[strallc:2356082] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbbb8c64a13]
[strallc:2356082] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbbb8d20ce5]
[strallc:2356082] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbbbaaf12c3]
[strallc:2356082] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbbbaafa7f9]
[strallc:2356082] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbbbaa9b628]
[strallc:2356082] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbbbaa9ec2d]
[strallc:2356082] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbbbaa9eea9]
[strallc:2356082] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbbc0173d23]
[strallc:2356082] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbbc01e848f]
[strallc:2356082] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbbc01f7d75]
[strallc:2356082] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbbc9435da5]
[strallc:2356082] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbbc9436285]
[strallc:2356082] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x562afec60ed3]
[strallc:2356082] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbbc92db1cb]
[strallc:2356082] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbbc92e1183]
[strallc:2356082] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbbc92e3093]
[strallc:2356082] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbbc92e3c57]
[strallc:2356082] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x562afec5ef5f]
[strallc:2356082] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbbbfa29d90]
[strallc:2356082] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbbbfa29e40]
[strallc:2356082] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x562afec5f055]
[strallc:2356082] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 16 05:35 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.92e-06)

Running unit tests ...

[strallc:2356088] *** Process received signal ***
[strallc:2356088] Signal: Floating point exception (8)
[strallc:2356088] Signal code: Invalid floating point operation (7)
[strallc:2356088] Failing at address: 0x7fcaf6348120
[strallc:2356088] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcafce42520]
[strallc:2356088] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcaf6348120]
[strallc:2356088] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcaf62c8c1a]
[strallc:2356088] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcaf63683e3]
[strallc:2356088] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcaf6064a13]
[strallc:2356088] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcaf6120ce5]
[strallc:2356088] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcaf7ef12c3]
[strallc:2356088] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcaf7efa7f9]
[strallc:2356088] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcaf7e9b628]
[strallc:2356088] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcaf7e9ec2d]
[strallc:2356088] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcaf7e9eea9]
[strallc:2356088] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcafd996d23]
[strallc:2356088] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcafdf1248f]
[strallc:2356088] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcafdf21d75]
[strallc:2356088] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fcb0693a540]
[strallc:2356088] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55ba7fbca562]
[strallc:2356088] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcb069091cb]
[strallc:2356088] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcb0690f183]
[strallc:2356088] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcb06911093]
[strallc:2356088] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcb06911c57]
[strallc:2356088] [20] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55ba7fbc884f]
[strallc:2356088] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcafce29d90]
[strallc:2356088] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcafce29e40]
[strallc:2356088] [23] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55ba7fbc8945]
[strallc:2356088] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 16 05:35 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.34e-06)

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
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000038 s

TachoSolver: Release
====================
[Passed] (0.000582 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000163 sec)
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
             total time spent:                                  0.000005 s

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
[Passed] (0.000146 sec)
[strallc:2356094] *** Process received signal ***
[strallc:2356094] Signal: Floating point exception (8)
[strallc:2356094] Signal code: Invalid floating point operation (7)
[strallc:2356094] Failing at address: 0x7f0b46948120
[strallc:2356094] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b4ca42520]
[strallc:2356094] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0b46948120]
[strallc:2356094] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0b468c8c1a]
[strallc:2356094] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0b469683e3]
[strallc:2356094] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0b46664a13]
[strallc:2356094] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0b46720ce5]
[strallc:2356094] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0b47ab52c3]
[strallc:2356094] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0b47abe7f9]
[strallc:2356094] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0b47a5f628]
[strallc:2356094] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0b47a62c2d]
[strallc:2356094] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0b47a62ea9]
[strallc:2356094] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b4d596d23]
[strallc:2356094] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b4db3248f]
[strallc:2356094] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b4db41d75]
[strallc:2356094] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0b571beda5]
[strallc:2356094] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b571bf285]
[strallc:2356094] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55e0bf546b56]
[strallc:2356094] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b570fa1cb]
[strallc:2356094] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b57100183]
[strallc:2356094] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b57102093]
[strallc:2356094] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b57102c57]
[strallc:2356094] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55e0bf538fff]
[strallc:2356094] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b4ca29d90]
[strallc:2356094] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b4ca29e40]
[strallc:2356094] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55e0bf5390f5]
[strallc:2356094] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 16 05:35 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.9e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000195 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.93e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00011 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.22e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.4e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.08e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.01e-05 sec)
[strallc:2356100] *** Process received signal ***
[strallc:2356100] Signal: Floating point exception (8)
[strallc:2356100] Signal code: Invalid floating point operation (7)
[strallc:2356100] Failing at address: 0x7f7b38948120
[strallc:2356100] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7b3f042520]
[strallc:2356100] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7b38948120]
[strallc:2356100] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7b388c8c1a]
[strallc:2356100] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7b389683e3]
[strallc:2356100] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7b38664a13]
[strallc:2356100] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7b38720ce5]
[strallc:2356100] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7b39af12c3]
[strallc:2356100] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7b39afa7f9]
[strallc:2356100] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7b39a9b628]
[strallc:2356100] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7b39a9ec2d]
[strallc:2356100] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7b39a9eea9]
[strallc:2356100] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7b4082ad23]
[strallc:2356100] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7b408b048f]
[strallc:2356100] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7b408bfd75]
[strallc:2356100] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7b491e7da5]
[strallc:2356100] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7b491e8285]
[strallc:2356100] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f0b4b9dc98]
[strallc:2356100] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7b409e01cb]
[strallc:2356100] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7b409e6183]
[strallc:2356100] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7b409e8093]
[strallc:2356100] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7b409e8c57]
[strallc:2356100] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55f0b4b94e1f]
[strallc:2356100] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7b3f029d90]
[strallc:2356100] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7b3f029e40]
[strallc:2356100] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55f0b4b94f15]
[strallc:2356100] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 16 05:35 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.05e-06)

Running unit tests ...

[strallc:2356106] *** Process received signal ***
[strallc:2356106] Signal: Floating point exception (8)
[strallc:2356106] Signal code: Invalid floating point operation (7)
[strallc:2356106] Failing at address: 0x7f549b548120
[strallc:2356106] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f54a1c42520]
[strallc:2356106] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f549b548120]
[strallc:2356106] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f549b4c8c1a]
[strallc:2356106] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f549b5683e3]
[strallc:2356106] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f549b264a13]
[strallc:2356106] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f549b320ce5]
[strallc:2356106] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f549c6f12c3]
[strallc:2356106] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f549c6fa7f9]
[strallc:2356106] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f549c69b628]
[strallc:2356106] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f549c69ec2d]
[strallc:2356106] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f549c69eea9]
[strallc:2356106] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f54a278ad23]
[strallc:2356106] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f54a2d0148f]
[strallc:2356106] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f54a2d10d75]
[strallc:2356106] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f54abdc3da5]
[strallc:2356106] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f54abdc4285]
[strallc:2356106] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55e2d673480f]
[strallc:2356106] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f54a35511cb]
[strallc:2356106] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f54a3557183]
[strallc:2356106] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f54a3559093]
[strallc:2356106] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f54a3559c57]
[strallc:2356106] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55e2d6730d5f]
[strallc:2356106] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f54a1c29d90]
[strallc:2356106] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f54a1c29e40]
[strallc:2356106] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55e2d6730e55]
[strallc:2356106] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 16 05:35 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.03e-06)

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
             time for copying A into supernodes:                0.000050 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000099 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000013 s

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
[Passed] (0.00859 sec)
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
[Passed] (0.00564 sec)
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
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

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
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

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
[Passed] (0.0241 sec)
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
[Passed] (0.00392 sec)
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
             time for copying A into supernodes:                0.000005 s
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
[Passed] (0.00391 sec)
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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000033 s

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
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000047 s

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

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
[Passed] (0.0188 sec)

Total Time: 0.0651 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 16 05:35 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.67e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.95e-05 sec)
[strallc:2356118] *** Process received signal ***
[strallc:2356118] Signal: Floating point exception (8)
[strallc:2356118] Signal code: Invalid floating point operation (7)
[strallc:2356118] Failing at address: 0x7fcc44148120
[strallc:2356118] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcc4ac42520]
[strallc:2356118] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcc44148120]
[strallc:2356118] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcc440c8c1a]
[strallc:2356118] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcc441683e3]
[strallc:2356118] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcc43e64a13]
[strallc:2356118] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcc43f20ce5]
[strallc:2356118] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcc45cf12c3]
[strallc:2356118] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcc45cfa7f9]
[strallc:2356118] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcc45c9b628]
[strallc:2356118] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcc45c9ec2d]
[strallc:2356118] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcc45c9eea9]
[strallc:2356118] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcc4b396d23]
[strallc:2356118] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcc4bd6a48f]
[strallc:2356118] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcc4bd79d75]
[strallc:2356118] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcc546a6da5]
[strallc:2356118] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcc546a7285]
[strallc:2356118] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55b9b33a374b]
[strallc:2356118] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcc4beb91cb]
[strallc:2356118] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcc4bebf183]
[strallc:2356118] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcc4bec1093]
[strallc:2356118] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcc4bec1c57]
[strallc:2356118] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55b9b339329f]
[strallc:2356118] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcc4ac29d90]
[strallc:2356118] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcc4ac29e40]
[strallc:2356118] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55b9b3393395]
[strallc:2356118] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 16 05:35 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

[strallc:2356124] *** Process received signal ***
[strallc:2356124] Signal: Floating point exception (8)
[strallc:2356124] Signal code: Invalid floating point operation (7)
[strallc:2356124] Failing at address: 0x7f1783f48120
[strallc:2356124] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f178aa42520]
[strallc:2356124] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1783f48120]
[strallc:2356124] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1783ec8c1a]
[strallc:2356124] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1783f683e3]
[strallc:2356124] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1783c64a13]
[strallc:2356124] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1783d20ce5]
[strallc:2356124] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1785af12c3]
[strallc:2356124] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1785afa7f9]
[strallc:2356124] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1785a9b628]
[strallc:2356124] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1785a9ec2d]
[strallc:2356124] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1785a9eea9]
[strallc:2356124] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7f178b596d23]
[strallc:2356124] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f17944b248f]
[strallc:2356124] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f17944c1d75]
[strallc:2356124] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1794591da5]
[strallc:2356124] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1794592285]
[strallc:2356124] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5635bd90d888]
[strallc:2356124] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f179455e1cb]
[strallc:2356124] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1794564183]
[strallc:2356124] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1794566093]
[strallc:2356124] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1794566c57]
[strallc:2356124] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5635bd8efaef]
[strallc:2356124] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f178aa29d90]
[strallc:2356124] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f178aa29e40]
[strallc:2356124] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5635bd8efbe5]
[strallc:2356124] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 16 05:35 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

[strallc:2356130] *** Process received signal ***
[strallc:2356130] Signal: Floating point exception (8)
[strallc:2356130] Signal code: Invalid floating point operation (7)
[strallc:2356130] Failing at address: 0x7fface548120
[strallc:2356130] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffad4c42520]
[strallc:2356130] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fface548120]
[strallc:2356130] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fface4c8c1a]
[strallc:2356130] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fface5683e3]
[strallc:2356130] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fface264a13]
[strallc:2356130] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-bx43dulw4qbv4qritrevmjf3alae5h2c/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fface320ce5]
[strallc:2356130] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffacf6f12c3]
[strallc:2356130] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffacf6fa7f9]
[strallc:2356130] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffacf69b628]
[strallc:2356130] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffacf69ec2d]
[strallc:2356130] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nts2rs5x735shnpabrmp7x7lj64hc7t7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffacf69eea9]
[strallc:2356130] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffad5d96d23]
[strallc:2356130] [12] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffad645948f]
[strallc:2356130] [13] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffad6468d75]
[strallc:2356130] [14] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffadee8cda5]
[strallc:2356130] [15] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffadee8d285]
[strallc:2356130] [16] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x562423bc9033]
[strallc:2356130] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffaded321cb]
[strallc:2356130] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffaded38183]
[strallc:2356130] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffaded3a093]
[strallc:2356130] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7trkatya6uozi7c7w44q4of425foduxd/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffaded3ac57]
[strallc:2356130] [21] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x562423bc0bef]
[strallc:2356130] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffad4c29d90]
[strallc:2356130] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffad4c29e40]
[strallc:2356130] [24] /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x562423bc0ce5]
[strallc:2356130] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 16 05:35 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runTachoSolverUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.7e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.6298e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.889e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000061 s

ExternalInterface:: factorize time 8.0535e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000040 s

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

tacho:: solve time (10) = 0.000207959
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

tacho:: solve time (10) = 0.000170319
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

ExternalInterface:: analyze time 1.1759e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.383e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000042 s

ExternalInterface:: factorize time 5.6336e-05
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

tacho:: solve time (10) = 0.000169482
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

tacho:: solve time (10) = 0.00016187
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00107 sec)

Total Time: 0.00114 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 16 05:35 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-ailu475756r4utkkdlpq6kx2bem4daku/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests
"runMeshMapUnitTests" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.56e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0101 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00767 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00292 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00112 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00533 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.73e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (4.77e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00359 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00341 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00332 sec)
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
 [FAILED]  (0.00123 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0037 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00348 sec)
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
 [FAILED]  (0.00127 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00355 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.1 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.4 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[35462,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.65 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 16 05:35 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-t2yjm75/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 16 05:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.9e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.2e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000125 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (4e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.8e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (5.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.3e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.2e-05 sec)

Total Time: 0.000706 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 16 05:35 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 16 05:35 MST
