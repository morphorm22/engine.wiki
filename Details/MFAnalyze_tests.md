Start testing: Nov 07 04:59 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.84e-06)

Running unit tests ...

[strallc:2929275] *** Process received signal ***
[strallc:2929275] Signal: Floating point exception (8)
[strallc:2929275] Signal code: Invalid floating point operation (7)
[strallc:2929275] Failing at address: 0x7f2cb8548120
[strallc:2929275] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2cbf042520]
[strallc:2929275] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2cb8548120]
[strallc:2929275] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2cb84c8c1a]
[strallc:2929275] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2cb85683e3]
[strallc:2929275] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2cb8264a13]
[strallc:2929275] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2cb8320ce5]
[strallc:2929275] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2cba0f12c3]
[strallc:2929275] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2cba0fa7f9]
[strallc:2929275] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2cba09b628]
[strallc:2929275] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2cba09ec2d]
[strallc:2929275] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2cba09eea9]
[strallc:2929275] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2cbf796d23]
[strallc:2929275] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2cc010148f]
[strallc:2929275] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2cc0110d75]
[strallc:2929275] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2cc8a4bda5]
[strallc:2929275] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2cc8a4c285]
[strallc:2929275] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x563c85b045f6]
[strallc:2929275] [17] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x563c85b0600d]
[strallc:2929275] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2cc88f11cb]
[strallc:2929275] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2cc88f7183]
[strallc:2929275] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2cc88f9093]
[strallc:2929275] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2cc88f9c57]
[strallc:2929275] [22] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x563c85adcb7f]
[strallc:2929275] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2cbf029d90]
[strallc:2929275] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2cbf029e40]
[strallc:2929275] [25] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x563c85adcc75]
[strallc:2929275] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 07 04:59 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runBLASUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.94e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.32e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.45e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.4e-06 sec)
[strallc:2929281] *** Process received signal ***
[strallc:2929281] Signal: Floating point exception (8)
[strallc:2929281] Signal code: Invalid floating point operation (7)
[strallc:2929281] Failing at address: 0x7ff5a5348120
[strallc:2929281] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff5b4a42520]
[strallc:2929281] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff5a5348120]
[strallc:2929281] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff5a52c8c1a]
[strallc:2929281] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff5a53683e3]
[strallc:2929281] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff5a5064a13]
[strallc:2929281] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff5a5120ce5]
[strallc:2929281] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff5a5ef12c3]
[strallc:2929281] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff5a5efa7f9]
[strallc:2929281] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff5a5e9b628]
[strallc:2929281] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff5a5e9ec2d]
[strallc:2929281] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff5a5e9eea9]
[strallc:2929281] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff5b4c92d23]
[strallc:2929281] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff5b5c2f48f]
[strallc:2929281] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff5b5c3ed75]
[strallc:2929281] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff5b5db6da5]
[strallc:2929281] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff5b5db7285]
[strallc:2929281] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55ea8fa5cca8]
[strallc:2929281] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff5b5d831cb]
[strallc:2929281] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff5b5d89183]
[strallc:2929281] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff5b5d8b093]
[strallc:2929281] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff5b5d8bc57]
[strallc:2929281] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests(main+0x4f)[0x55ea8fa5a9af]
[strallc:2929281] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff5b4a29d90]
[strallc:2929281] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff5b4a29e40]
[strallc:2929281] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests(_start+0x25)[0x55ea8fa5aaa5]
[strallc:2929281] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 07 04:59 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElectroThermalUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[strallc:2929287] *** Process received signal ***
[strallc:2929287] Signal: Floating point exception (8)
[strallc:2929287] Signal code: Invalid floating point operation (7)
[strallc:2929287] Failing at address: 0x7fbfc8748120
[strallc:2929287] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbfcf242520]
[strallc:2929287] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbfc8748120]
[strallc:2929287] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbfc86c8c1a]
[strallc:2929287] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbfc87683e3]
[strallc:2929287] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbfc8464a13]
[strallc:2929287] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbfc8520ce5]
[strallc:2929287] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbfca2f12c3]
[strallc:2929287] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbfca2fa7f9]
[strallc:2929287] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbfca29b628]
[strallc:2929287] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbfca29ec2d]
[strallc:2929287] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbfca29eea9]
[strallc:2929287] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbfd0308d23]
[strallc:2929287] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbfd038948f]
[strallc:2929287] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbfd0398d75]
[strallc:2929287] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbfd8cc8da5]
[strallc:2929287] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbfd8cc9285]
[strallc:2929287] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55980ad3b712]
[strallc:2929287] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbfd04b91cb]
[strallc:2929287] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbfd04bf183]
[strallc:2929287] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbfd04c1093]
[strallc:2929287] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbfd04c1c57]
[strallc:2929287] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55980ad3944f]
[strallc:2929287] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbfcf229d90]
[strallc:2929287] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbfcf229e40]
[strallc:2929287] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55980ad39545]
[strallc:2929287] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 07 04:59 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.23e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000284 sec)
[strallc:2929293] *** Process received signal ***
[strallc:2929293] Signal: Floating point exception (8)
[strallc:2929293] Signal code: Invalid floating point operation (7)
[strallc:2929293] Failing at address: 0x7f186dd48120
[strallc:2929293] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1874842520]
[strallc:2929293] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f186dd48120]
[strallc:2929293] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f186dcc8c1a]
[strallc:2929293] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f186dd683e3]
[strallc:2929293] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f186da64a13]
[strallc:2929293] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f186db20ce5]
[strallc:2929293] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f186f8f12c3]
[strallc:2929293] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f186f8fa7f9]
[strallc:2929293] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f186f89b628]
[strallc:2929293] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f186f89ec2d]
[strallc:2929293] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f186f89eea9]
[strallc:2929293] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1874eafd23]
[strallc:2929293] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f187597848f]
[strallc:2929293] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1875987d75]
[strallc:2929293] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f187e216da5]
[strallc:2929293] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f187e217285]
[strallc:2929293] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55bce715cd6e]
[strallc:2929293] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f18759e01cb]
[strallc:2929293] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f18759e6183]
[strallc:2929293] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f18759e8093]
[strallc:2929293] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f18759e8c57]
[strallc:2929293] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55bce71588df]
[strallc:2929293] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1874829d90]
[strallc:2929293] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1874829e40]
[strallc:2929293] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55bce71589d5]
[strallc:2929293] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 07 04:59 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.87e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00014 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.32e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.4e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.91e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.08e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.94e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.4e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.09e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.04e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.41e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.38e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000143 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.48e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.97e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.76e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.96e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.97e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.6e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.54e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.51e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.44e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.39e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.37e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.41e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.43e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.41e-05 sec)

Total Time: 0.00195 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 07 04:59 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000202 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.35e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000166 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00128 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000135 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00129 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000121 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000429 sec)

Total Time: 0.00378 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 07 04:59 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runMaterialBasisUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000291 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (9.47e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (8.72e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (9.78e-05 sec)

Total Time: 0.000673 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 07 04:59 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runReadDataUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.43e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.57e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.19e-05 sec)
[strallc:2929317] *** Process received signal ***
[strallc:2929317] Signal: Floating point exception (8)
[strallc:2929317] Signal code: Invalid floating point operation (7)
[strallc:2929317] Failing at address: 0x7ff080548120
[strallc:2929317] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff087042520]
[strallc:2929317] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff080548120]
[strallc:2929317] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff0804c8c1a]
[strallc:2929317] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff0805683e3]
[strallc:2929317] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff080264a13]
[strallc:2929317] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff080320ce5]
[strallc:2929317] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff0820f12c3]
[strallc:2929317] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff0820fa7f9]
[strallc:2929317] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff08209b628]
[strallc:2929317] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff08209ec2d]
[strallc:2929317] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff08209eea9]
[strallc:2929317] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff0876afd23]
[strallc:2929317] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff08817848f]
[strallc:2929317] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff088187d75]
[strallc:2929317] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff0908f8da5]
[strallc:2929317] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff0908f9285]
[strallc:2929317] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55b25bba88f7]
[strallc:2929317] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff0881e01cb]
[strallc:2929317] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff0881e6183]
[strallc:2929317] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff0881e8093]
[strallc:2929317] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff0881e8c57]
[strallc:2929317] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests(main+0x4f)[0x55b25bba457f]
[strallc:2929317] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff087029d90]
[strallc:2929317] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff087029e40]
[strallc:2929317] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests(_start+0x25)[0x55b25bba4675]
[strallc:2929317] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 07 04:59 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-06)

Running unit tests ...

[strallc:2929323] *** Process received signal ***
[strallc:2929323] Signal: Floating point exception (8)
[strallc:2929323] Signal code: Invalid floating point operation (7)
[strallc:2929323] Failing at address: 0x7f3c81748120
[strallc:2929323] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3c88242520]
[strallc:2929323] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3c81748120]
[strallc:2929323] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3c816c8c1a]
[strallc:2929323] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3c817683e3]
[strallc:2929323] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3c81464a13]
[strallc:2929323] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3c81520ce5]
[strallc:2929323] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3c832f12c3]
[strallc:2929323] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3c832fa7f9]
[strallc:2929323] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3c8329b628]
[strallc:2929323] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3c8329ec2d]
[strallc:2929323] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3c8329eea9]
[strallc:2929323] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3c888afd23]
[strallc:2929323] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3c8935848f]
[strallc:2929323] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3c89367d75]
[strallc:2929323] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3c91beada5]
[strallc:2929323] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3c91beb285]
[strallc:2929323] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x555f579e3b84]
[strallc:2929323] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3c893e01cb]
[strallc:2929323] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3c893e6183]
[strallc:2929323] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3c893e8093]
[strallc:2929323] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3c893e8c57]
[strallc:2929323] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x555f579e13df]
[strallc:2929323] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3c88229d90]
[strallc:2929323] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3c88229e40]
[strallc:2929323] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x555f579e14d5]
[strallc:2929323] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 07 04:59 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElementUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.63e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.44e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.57e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.35e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.51e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (8.45e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.05e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.14e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.45e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.05e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.47e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.46e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000187 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.00019 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.46e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.13e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.03e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.63e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.06e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000141 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.79e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.33e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.77e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.42e-05 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.92e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.12e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.14e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.09e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.03e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.71e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.16e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.39e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.05e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.42e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.53e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.17e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.44e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.49e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.98e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.56e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (7.69e-05 sec)
[strallc:2929329] *** Process received signal ***
[strallc:2929329] Signal: Floating point exception (8)
[strallc:2929329] Signal code: Invalid floating point operation (7)
[strallc:2929329] Failing at address: 0x7fecea548120
[strallc:2929329] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fecf9e42520]
[strallc:2929329] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fecea548120]
[strallc:2929329] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fecea4c8c1a]
[strallc:2929329] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fecea5683e3]
[strallc:2929329] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fecea264a13]
[strallc:2929329] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fecea320ce5]
[strallc:2929329] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fecebcf12c3]
[strallc:2929329] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fecebcfa7f9]
[strallc:2929329] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fecebc9b628]
[strallc:2929329] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fecebc9ec2d]
[strallc:2929329] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fecebc9eea9]
[strallc:2929329] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fecfa086d23]
[strallc:2929329] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fecfa5c848f]
[strallc:2929329] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fecfa5d7d75]
[strallc:2929329] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fecfac80da5]
[strallc:2929329] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fecfac81285]
[strallc:2929329] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5586a7dec788]
[strallc:2929329] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fecfab261cb]
[strallc:2929329] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fecfab2c183]
[strallc:2929329] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fecfab2e093]
[strallc:2929329] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fecfab2ec57]
[strallc:2929329] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests(main+0x4f)[0x5586a7dc2e9f]
[strallc:2929329] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fecf9e29d90]
[strallc:2929329] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fecf9e29e40]
[strallc:2929329] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests(_start+0x25)[0x5586a7dc2f95]
[strallc:2929329] *** End of error message ***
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
"runElementUnitTests" end time: Nov 07 04:59 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.08e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000512 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000127 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.88e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.26e-05 sec)

Total Time: 0.000829 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 07 04:59 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runTensorNormUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.91e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000259 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000211 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (7.15e-05 sec)

Total Time: 0.000648 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 07 04:59 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.87e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.23e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.03e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.22e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.31e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.15e-06 sec)

Total Time: 0.000105 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 07 04:59 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runThermostaticUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000139 sec)
[strallc:2929353] *** Process received signal ***
[strallc:2929353] Signal: Floating point exception (8)
[strallc:2929353] Signal code: Invalid floating point operation (7)
[strallc:2929353] Failing at address: 0x7f2dc2f48120
[strallc:2929353] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2dc9a42520]
[strallc:2929353] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2dc2f48120]
[strallc:2929353] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2dc2ec8c1a]
[strallc:2929353] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2dc2f683e3]
[strallc:2929353] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2dc2c64a13]
[strallc:2929353] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2dc2d20ce5]
[strallc:2929353] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2dc4af12c3]
[strallc:2929353] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2dc4afa7f9]
[strallc:2929353] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2dc4a9b628]
[strallc:2929353] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2dc4a9ec2d]
[strallc:2929353] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2dc4a9eea9]
[strallc:2929353] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2dca573d23]
[strallc:2929353] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2dca5e848f]
[strallc:2929353] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2dca5f7d75]
[strallc:2929353] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2dd3526da5]
[strallc:2929353] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2dd3527285]
[strallc:2929353] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564877e9bc58]
[strallc:2929353] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2dd34f31cb]
[strallc:2929353] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2dd34f9183]
[strallc:2929353] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2dd34fb093]
[strallc:2929353] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2dd34fbc57]
[strallc:2929353] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests(main+0x4f)[0x564877e8b1ef]
[strallc:2929353] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2dc9a29d90]
[strallc:2929353] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2dc9a29e40]
[strallc:2929353] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests(_start+0x25)[0x564877e8b2e5]
[strallc:2929353] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 07 04:59 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElastostaticUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

Running unit tests ...

[strallc:2929359] *** Process received signal ***
[strallc:2929359] Signal: Floating point exception (8)
[strallc:2929359] Signal code: Invalid floating point operation (7)
[strallc:2929359] Failing at address: 0x7ff0d5748120
[strallc:2929359] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff0dc242520]
[strallc:2929359] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff0d5748120]
[strallc:2929359] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff0d56c8c1a]
[strallc:2929359] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff0d57683e3]
[strallc:2929359] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff0d5464a13]
[strallc:2929359] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff0d5520ce5]
[strallc:2929359] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff0d72f12c3]
[strallc:2929359] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff0d72fa7f9]
[strallc:2929359] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff0d729b628]
[strallc:2929359] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff0d729ec2d]
[strallc:2929359] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff0d729eea9]
[strallc:2929359] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff0dd312d23]
[strallc:2929359] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff0dd39848f]
[strallc:2929359] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff0dd3a7d75]
[strallc:2929359] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff0e5db8da5]
[strallc:2929359] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff0e5db9285]
[strallc:2929359] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56215ce8b323]
[strallc:2929359] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff0e5d851cb]
[strallc:2929359] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff0e5d8b183]
[strallc:2929359] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff0e5d8d093]
[strallc:2929359] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff0e5d8dc57]
[strallc:2929359] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56215ce7b11f]
[strallc:2929359] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff0dc229d90]
[strallc:2929359] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff0dc229e40]
[strallc:2929359] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56215ce7b215]
[strallc:2929359] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 07 04:59 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

[strallc:2929365] *** Process received signal ***
[strallc:2929365] Signal: Floating point exception (8)
[strallc:2929365] Signal code: Invalid floating point operation (7)
[strallc:2929365] Failing at address: 0x7f4705948120
[strallc:2929365] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f470c442520]
[strallc:2929365] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4705948120]
[strallc:2929365] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f47058c8c1a]
[strallc:2929365] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f47059683e3]
[strallc:2929365] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4705664a13]
[strallc:2929365] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4705720ce5]
[strallc:2929365] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f47074f12c3]
[strallc:2929365] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f47074fa7f9]
[strallc:2929365] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f470749b628]
[strallc:2929365] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f470749ec2d]
[strallc:2929365] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f470749eea9]
[strallc:2929365] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f470caafd23]
[strallc:2929365] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f470d53948f]
[strallc:2929365] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f470d548d75]
[strallc:2929365] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4715dd9da5]
[strallc:2929365] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4715dda285]
[strallc:2929365] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x556f10f622b3]
[strallc:2929365] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f470d5e01cb]
[strallc:2929365] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f470d5e6183]
[strallc:2929365] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f470d5e8093]
[strallc:2929365] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f470d5e8c57]
[strallc:2929365] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x556f10f4d95f]
[strallc:2929365] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f470c429d90]
[strallc:2929365] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f470c429e40]
[strallc:2929365] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x556f10f4da55]
[strallc:2929365] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 07 04:59 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runThermoelasticUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

[strallc:2929371] *** Process received signal ***
[strallc:2929371] Signal: Floating point exception (8)
[strallc:2929371] Signal code: Invalid floating point operation (7)
[strallc:2929371] Failing at address: 0x7f317c348120
[strallc:2929371] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3182e42520]
[strallc:2929371] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f317c348120]
[strallc:2929371] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f317c2c8c1a]
[strallc:2929371] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f317c3683e3]
[strallc:2929371] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f317c064a13]
[strallc:2929371] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f317c120ce5]
[strallc:2929371] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f317def12c3]
[strallc:2929371] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f317defa7f9]
[strallc:2929371] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f317de9b628]
[strallc:2929371] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f317de9ec2d]
[strallc:2929371] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f317de9eea9]
[strallc:2929371] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3183973d23]
[strallc:2929371] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f31839e848f]
[strallc:2929371] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f31839f7d75]
[strallc:2929371] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f318c922540]
[strallc:2929371] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x557ecc484c89]
[strallc:2929371] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f318c8f11cb]
[strallc:2929371] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f318c8f7183]
[strallc:2929371] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f318c8f9093]
[strallc:2929371] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f318c8f9c57]
[strallc:2929371] [20] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x557ecc48190f]
[strallc:2929371] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3182e29d90]
[strallc:2929371] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3182e29e40]
[strallc:2929371] [23] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x557ecc481a05]
[strallc:2929371] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 07 04:59 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runAugLagStressUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.67e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.29e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.23e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.85e-05 sec)
[strallc:2929377] *** Process received signal ***
[strallc:2929377] Signal: Floating point exception (8)
[strallc:2929377] Signal code: Invalid floating point operation (7)
[strallc:2929377] Failing at address: 0x7fc584f48120
[strallc:2929377] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc58b642520]
[strallc:2929377] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc584f48120]
[strallc:2929377] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc584ec8c1a]
[strallc:2929377] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc584f683e3]
[strallc:2929377] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc584c64a13]
[strallc:2929377] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc584d20ce5]
[strallc:2929377] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc5860f12c3]
[strallc:2929377] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc5860fa7f9]
[strallc:2929377] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc58609b628]
[strallc:2929377] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc58609ec2d]
[strallc:2929377] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc58609eea9]
[strallc:2929377] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc58c18ad23]
[strallc:2929377] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc58c70148f]
[strallc:2929377] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc58c710d75]
[strallc:2929377] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc59573eda5]
[strallc:2929377] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc59573f285]
[strallc:2929377] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562e4de8a138]
[strallc:2929377] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc59570b1cb]
[strallc:2929377] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc595711183]
[strallc:2929377] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc595713093]
[strallc:2929377] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc595713c57]
[strallc:2929377] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests(main+0x4f)[0x562e4de8079f]
[strallc:2929377] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc58b629d90]
[strallc:2929377] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc58b629e40]
[strallc:2929377] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests(_start+0x25)[0x562e4de80895]
[strallc:2929377] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 07 04:59 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElectrostaticsUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

[strallc:2929383] *** Process received signal ***
[strallc:2929383] Signal: Floating point exception (8)
[strallc:2929383] Signal code: Invalid floating point operation (7)
[strallc:2929383] Failing at address: 0x7f749ed48120
[strallc:2929383] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f74a5842520]
[strallc:2929383] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f749ed48120]
[strallc:2929383] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f749ecc8c1a]
[strallc:2929383] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f749ed683e3]
[strallc:2929383] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f749ea64a13]
[strallc:2929383] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f749eb20ce5]
[strallc:2929383] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f74a08f12c3]
[strallc:2929383] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f74a08fa7f9]
[strallc:2929383] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f74a089b628]
[strallc:2929383] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f74a089ec2d]
[strallc:2929383] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f74a089eea9]
[strallc:2929383] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f74a6934d23]
[strallc:2929383] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f74a69a948f]
[strallc:2929383] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f74a69b8d75]
[strallc:2929383] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f74af2f3da5]
[strallc:2929383] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f74af2f4285]
[strallc:2929383] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a14d667748]
[strallc:2929383] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f74a6ab91cb]
[strallc:2929383] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f74a6abf183]
[strallc:2929383] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f74a6ac1093]
[strallc:2929383] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f74a6ac1c57]
[strallc:2929383] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55a14d66290f]
[strallc:2929383] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f74a5829d90]
[strallc:2929383] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f74a5829e40]
[strallc:2929383] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55a14d662a05]
[strallc:2929383] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 07 04:59 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElectroelasticUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.01e-06)

Running unit tests ...

[strallc:2929389] *** Process received signal ***
[strallc:2929389] Signal: Floating point exception (8)
[strallc:2929389] Signal code: Invalid floating point operation (7)
[strallc:2929389] Failing at address: 0x7f2e7fd48120
[strallc:2929389] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2e86842520]
[strallc:2929389] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2e7fd48120]
[strallc:2929389] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2e7fcc8c1a]
[strallc:2929389] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2e7fd683e3]
[strallc:2929389] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2e7fa64a13]
[strallc:2929389] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2e7fb20ce5]
[strallc:2929389] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2e818f12c3]
[strallc:2929389] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2e818fa7f9]
[strallc:2929389] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2e8189b628]
[strallc:2929389] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2e8189ec2d]
[strallc:2929389] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2e8189eea9]
[strallc:2929389] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2e87396d23]
[strallc:2929389] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2e902d448f]
[strallc:2929389] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2e902e3d75]
[strallc:2929389] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2e903b3da5]
[strallc:2929389] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2e903b4285]
[strallc:2929389] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5565213a0ed3]
[strallc:2929389] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2e903801cb]
[strallc:2929389] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2e90386183]
[strallc:2929389] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2e90388093]
[strallc:2929389] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2e90388c57]
[strallc:2929389] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55652139ef5f]
[strallc:2929389] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2e86829d90]
[strallc:2929389] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2e86829e40]
[strallc:2929389] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55652139f055]
[strallc:2929389] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 07 04:59 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 07 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.92e-06)

Running unit tests ...

[strallc:2929395] *** Process received signal ***
[strallc:2929395] Signal: Floating point exception (8)
[strallc:2929395] Signal code: Invalid floating point operation (7)
[strallc:2929395] Failing at address: 0x7fb71e548120
[strallc:2929395] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb725042520]
[strallc:2929395] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb71e548120]
[strallc:2929395] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb71e4c8c1a]
[strallc:2929395] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb71e5683e3]
[strallc:2929395] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb71e264a13]
[strallc:2929395] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb71e320ce5]
[strallc:2929395] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb7200f12c3]
[strallc:2929395] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb7200fa7f9]
[strallc:2929395] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb72009b628]
[strallc:2929395] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb72009ec2d]
[strallc:2929395] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb72009eea9]
[strallc:2929395] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb725796d23]
[strallc:2929395] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb72614048f]
[strallc:2929395] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb72614fd75]
[strallc:2929395] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fb72ea8f540]
[strallc:2929395] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55a69462d562]
[strallc:2929395] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb72e9371cb]
[strallc:2929395] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb72e93d183]
[strallc:2929395] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb72e93f093]
[strallc:2929395] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb72e93fc57]
[strallc:2929395] [20] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55a69462b84f]
[strallc:2929395] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb725029d90]
[strallc:2929395] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb725029e40]
[strallc:2929395] [23] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55a69462b945]
[strallc:2929395] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 07 05:00 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000037 s

TachoSolver: Release
====================
[Passed] (0.000556 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000157 sec)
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
             time for numeric factorization:                    0.000001 s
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
[Passed] (0.000142 sec)
[strallc:2929401] *** Process received signal ***
[strallc:2929401] Signal: Floating point exception (8)
[strallc:2929401] Signal code: Invalid floating point operation (7)
[strallc:2929401] Failing at address: 0x7f3c72b48120
[strallc:2929401] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3c78e42520]
[strallc:2929401] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3c72b48120]
[strallc:2929401] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3c72ac8c1a]
[strallc:2929401] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3c72b683e3]
[strallc:2929401] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3c72864a13]
[strallc:2929401] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3c72920ce5]
[strallc:2929401] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3c73cf12c3]
[strallc:2929401] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3c73cfa7f9]
[strallc:2929401] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3c73c9b628]
[strallc:2929401] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3c73c9ec2d]
[strallc:2929401] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3c73c9eea9]
[strallc:2929401] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3c794afd23]
[strallc:2929401] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3c79f5848f]
[strallc:2929401] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3c79f67d75]
[strallc:2929401] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3c8344fda5]
[strallc:2929401] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3c83450285]
[strallc:2929401] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5650e6e8ab56]
[strallc:2929401] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3c79fe01cb]
[strallc:2929401] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3c79fe6183]
[strallc:2929401] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3c79fe8093]
[strallc:2929401] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3c79fe8c57]
[strallc:2929401] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5650e6e7cfff]
[strallc:2929401] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3c78e29d90]
[strallc:2929401] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3c78e29e40]
[strallc:2929401] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5650e6e7d0f5]
[strallc:2929401] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 07 05:00 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.94e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000193 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.79e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (9.88e-05 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.12e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.37e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.13e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.98e-05 sec)
[strallc:2929407] *** Process received signal ***
[strallc:2929407] Signal: Floating point exception (8)
[strallc:2929407] Signal code: Invalid floating point operation (7)
[strallc:2929407] Failing at address: 0x7f308a148120
[strallc:2929407] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3090842520]
[strallc:2929407] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f308a148120]
[strallc:2929407] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f308a0c8c1a]
[strallc:2929407] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f308a1683e3]
[strallc:2929407] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3089e64a13]
[strallc:2929407] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3089f20ce5]
[strallc:2929407] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f308b2f12c3]
[strallc:2929407] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f308b2fa7f9]
[strallc:2929407] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f308b29b628]
[strallc:2929407] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f308b29ec2d]
[strallc:2929407] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f308b29eea9]
[strallc:2929407] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3091396d23]
[strallc:2929407] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f309209148f]
[strallc:2929407] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f30920a0d75]
[strallc:2929407] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f309a9deda5]
[strallc:2929407] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f309a9df285]
[strallc:2929407] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5581a7cb5c98]
[strallc:2929407] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f30921e01cb]
[strallc:2929407] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f30921e6183]
[strallc:2929407] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f30921e8093]
[strallc:2929407] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f30921e8c57]
[strallc:2929407] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x5581a7cace1f]
[strallc:2929407] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3090829d90]
[strallc:2929407] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3090829e40]
[strallc:2929407] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x5581a7cacf15]
[strallc:2929407] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 07 05:00 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

[strallc:2929413] *** Process received signal ***
[strallc:2929413] Signal: Floating point exception (8)
[strallc:2929413] Signal code: Invalid floating point operation (7)
[strallc:2929413] Failing at address: 0x7f427cd48120
[strallc:2929413] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4283442520]
[strallc:2929413] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f427cd48120]
[strallc:2929413] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f427ccc8c1a]
[strallc:2929413] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f427cd683e3]
[strallc:2929413] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f427ca64a13]
[strallc:2929413] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f427cb20ce5]
[strallc:2929413] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f427def12c3]
[strallc:2929413] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f427defa7f9]
[strallc:2929413] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f427de9b628]
[strallc:2929413] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f427de9ec2d]
[strallc:2929413] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f427de9eea9]
[strallc:2929413] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4284c2ad23]
[strallc:2929413] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4284cb048f]
[strallc:2929413] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4284cbfd75]
[strallc:2929413] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f428d676da5]
[strallc:2929413] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f428d677285]
[strallc:2929413] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55f16c9a180f]
[strallc:2929413] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4284de01cb]
[strallc:2929413] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4284de6183]
[strallc:2929413] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4284de8093]
[strallc:2929413] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4284de8c57]
[strallc:2929413] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55f16c99dd5f]
[strallc:2929413] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4283429d90]
[strallc:2929413] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4283429e40]
[strallc:2929413] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55f16c99de55]
[strallc:2929413] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 07 05:00 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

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
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000041 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.00767 sec)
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
[Passed] (0.00433 sec)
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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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
[Passed] (0.0249 sec)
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
[Passed] (0.0039 sec)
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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000032 s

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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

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
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.603116e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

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
             time for numeric solve:                            0.000006 s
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
             total time spent:                                  0.000030 s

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
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.871707e-12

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
             time for numeric solve:                            0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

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
[Passed] (0.0186 sec)

Total Time: 0.0633 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 07 05:00 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.77e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.87e-05 sec)
[strallc:2929425] *** Process received signal ***
[strallc:2929425] Signal: Floating point exception (8)
[strallc:2929425] Signal code: Invalid floating point operation (7)
[strallc:2929425] Failing at address: 0x7f2049b48120
[strallc:2929425] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2050642520]
[strallc:2929425] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2049b48120]
[strallc:2929425] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2049ac8c1a]
[strallc:2929425] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2049b683e3]
[strallc:2929425] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2049864a13]
[strallc:2929425] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2049920ce5]
[strallc:2929425] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f204b6f12c3]
[strallc:2929425] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f204b6fa7f9]
[strallc:2929425] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f204b69b628]
[strallc:2929425] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f204b69ec2d]
[strallc:2929425] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f204b69eea9]
[strallc:2929425] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2051708d23]
[strallc:2929425] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f205178948f]
[strallc:2929425] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2051798d75]
[strallc:2929425] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f205a0d0da5]
[strallc:2929425] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f205a0d1285]
[strallc:2929425] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55f7be6e274b]
[strallc:2929425] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f20518b91cb]
[strallc:2929425] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f20518bf183]
[strallc:2929425] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f20518c1093]
[strallc:2929425] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f20518c1c57]
[strallc:2929425] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55f7be6d229f]
[strallc:2929425] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2050629d90]
[strallc:2929425] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2050629e40]
[strallc:2929425] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55f7be6d2395]
[strallc:2929425] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 07 05:00 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.71e-06)

Running unit tests ...

[strallc:2929431] *** Process received signal ***
[strallc:2929431] Signal: Floating point exception (8)
[strallc:2929431] Signal code: Invalid floating point operation (7)
[strallc:2929431] Failing at address: 0x7f89f2d48120
[strallc:2929431] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f89f9842520]
[strallc:2929431] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f89f2d48120]
[strallc:2929431] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f89f2cc8c1a]
[strallc:2929431] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f89f2d683e3]
[strallc:2929431] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f89f2a64a13]
[strallc:2929431] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f89f2b20ce5]
[strallc:2929431] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f89f48f12c3]
[strallc:2929431] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f89f48fa7f9]
[strallc:2929431] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f89f489b628]
[strallc:2929431] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f89f489ec2d]
[strallc:2929431] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f89f489eea9]
[strallc:2929431] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f89fa915d23]
[strallc:2929431] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8a0309648f]
[strallc:2929431] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8a030a5d75]
[strallc:2929431] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8a0322cda5]
[strallc:2929431] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8a0322d285]
[strallc:2929431] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c438beb888]
[strallc:2929431] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f89fa9e01cb]
[strallc:2929431] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f89fa9e6183]
[strallc:2929431] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f89fa9e8093]
[strallc:2929431] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f89fa9e8c57]
[strallc:2929431] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55c438bcdaef]
[strallc:2929431] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f89f9829d90]
[strallc:2929431] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f89f9829e40]
[strallc:2929431] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55c438bcdbe5]
[strallc:2929431] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 07 05:00 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.91e-06)

Running unit tests ...

[strallc:2929437] *** Process received signal ***
[strallc:2929437] Signal: Floating point exception (8)
[strallc:2929437] Signal code: Invalid floating point operation (7)
[strallc:2929437] Failing at address: 0x7fe741148120
[strallc:2929437] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe747842520]
[strallc:2929437] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe741148120]
[strallc:2929437] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe7410c8c1a]
[strallc:2929437] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe7411683e3]
[strallc:2929437] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe740e64a13]
[strallc:2929437] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe740f20ce5]
[strallc:2929437] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe7422f12c3]
[strallc:2929437] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe7422fa7f9]
[strallc:2929437] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe74229b628]
[strallc:2929437] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe74229ec2d]
[strallc:2929437] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe74229eea9]
[strallc:2929437] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe74904fd23]
[strallc:2929437] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe7490d048f]
[strallc:2929437] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe7490dfd75]
[strallc:2929437] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe751a10da5]
[strallc:2929437] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe751a11285]
[strallc:2929437] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x560c6dee3033]
[strallc:2929437] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe7491e01cb]
[strallc:2929437] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe7491e6183]
[strallc:2929437] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe7491e8093]
[strallc:2929437] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe7491e8c57]
[strallc:2929437] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x560c6dedabef]
[strallc:2929437] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe747829d90]
[strallc:2929437] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe747829e40]
[strallc:2929437] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x560c6dedace5]
[strallc:2929437] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 07 05:00 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runTachoSolverUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.05e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.0941e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.371e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000068 s

ExternalInterface:: factorize time 8.6751e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000045 s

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

tacho:: solve time (10) = 0.000231393
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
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

tacho:: solve time (10) = 0.000184483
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

ExternalInterface:: analyze time 1.3057e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.62e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000042 s

ExternalInterface:: factorize time 5.8787e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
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

tacho:: solve time (10) = 0.000194749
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
             time for numeric solve:                            0.000177 s
             total time spent:                                  0.000178 s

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

tacho:: solve time (10) = 0.000363403
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00138 sec)

Total Time: 0.00146 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 07 05:00 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runMeshMapUnitTests" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.38e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0108 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00716 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00289 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00113 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00531 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (7.55e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.32e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00361 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00345 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00328 sec)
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
 [FAILED]  (0.00122 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00364 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00346 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00129 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00355 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.213 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.11 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

Total Time: 8.4 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[51716,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.65 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 07 05:00 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 07 05:00 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.9e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.000649 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 07 05:00 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 07 05:00 MST
