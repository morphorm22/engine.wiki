Start testing: Nov 05 04:58 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.23e-06)

Running unit tests ...

[strallc:2979876] *** Process received signal ***
[strallc:2979876] Signal: Floating point exception (8)
[strallc:2979876] Signal code: Invalid floating point operation (7)
[strallc:2979876] Failing at address: 0x7f3755548120
[strallc:2979876] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f375c042520]
[strallc:2979876] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3755548120]
[strallc:2979876] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f37554c8c1a]
[strallc:2979876] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f37555683e3]
[strallc:2979876] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3755264a13]
[strallc:2979876] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3755320ce5]
[strallc:2979876] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f37570f12c3]
[strallc:2979876] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f37570fa7f9]
[strallc:2979876] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f375709b628]
[strallc:2979876] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f375709ec2d]
[strallc:2979876] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f375709eea9]
[strallc:2979876] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f375c796d23]
[strallc:2979876] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f375d14048f]
[strallc:2979876] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f375d14fd75]
[strallc:2979876] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3765a95da5]
[strallc:2979876] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3765a96285]
[strallc:2979876] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x5628b2c855f6]
[strallc:2979876] [17] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5628b2c8700d]
[strallc:2979876] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f376593b1cb]
[strallc:2979876] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3765941183]
[strallc:2979876] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3765943093]
[strallc:2979876] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3765943c57]
[strallc:2979876] [22] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5628b2c5db7f]
[strallc:2979876] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f375c029d90]
[strallc:2979876] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f375c029e40]
[strallc:2979876] [25] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5628b2c5dc75]
[strallc:2979876] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 05 04:58 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runBLASUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.96e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.2e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.5e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.88e-06 sec)
[strallc:2979882] *** Process received signal ***
[strallc:2979882] Signal: Floating point exception (8)
[strallc:2979882] Signal code: Invalid floating point operation (7)
[strallc:2979882] Failing at address: 0x7f5b45b48120
[strallc:2979882] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5b55242520]
[strallc:2979882] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5b45b48120]
[strallc:2979882] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5b45ac8c1a]
[strallc:2979882] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5b45b683e3]
[strallc:2979882] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5b45864a13]
[strallc:2979882] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5b45920ce5]
[strallc:2979882] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5b466f12c3]
[strallc:2979882] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5b466fa7f9]
[strallc:2979882] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5b4669b628]
[strallc:2979882] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5b4669ec2d]
[strallc:2979882] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5b4669eea9]
[strallc:2979882] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5b5584ed23]
[strallc:2979882] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5b5643548f]
[strallc:2979882] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5b56444d75]
[strallc:2979882] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5b56514da5]
[strallc:2979882] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5b56515285]
[strallc:2979882] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55b160c97ca8]
[strallc:2979882] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5b564e11cb]
[strallc:2979882] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5b564e7183]
[strallc:2979882] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5b564e9093]
[strallc:2979882] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5b564e9c57]
[strallc:2979882] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests(main+0x4f)[0x55b160c959af]
[strallc:2979882] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5b55229d90]
[strallc:2979882] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5b55229e40]
[strallc:2979882] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BLASUnitTests(_start+0x25)[0x55b160c95aa5]
[strallc:2979882] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 05 04:58 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElectroThermalUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:2979888] *** Process received signal ***
[strallc:2979888] Signal: Floating point exception (8)
[strallc:2979888] Signal code: Invalid floating point operation (7)
[strallc:2979888] Failing at address: 0x7f1fe4b48120
[strallc:2979888] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1feb642520]
[strallc:2979888] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1fe4b48120]
[strallc:2979888] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1fe4ac8c1a]
[strallc:2979888] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1fe4b683e3]
[strallc:2979888] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1fe4864a13]
[strallc:2979888] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1fe4920ce5]
[strallc:2979888] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1fe66f12c3]
[strallc:2979888] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1fe66fa7f9]
[strallc:2979888] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1fe669b628]
[strallc:2979888] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1fe669ec2d]
[strallc:2979888] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1fe669eea9]
[strallc:2979888] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1febd96d23]
[strallc:2979888] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1fec70148f]
[strallc:2979888] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1fec710d75]
[strallc:2979888] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1ff504ada5]
[strallc:2979888] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1ff504b285]
[strallc:2979888] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5635f57a6712]
[strallc:2979888] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1ff4ef01cb]
[strallc:2979888] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1ff4ef6183]
[strallc:2979888] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1ff4ef8093]
[strallc:2979888] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1ff4ef8c57]
[strallc:2979888] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5635f57a444f]
[strallc:2979888] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1feb629d90]
[strallc:2979888] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1feb629e40]
[strallc:2979888] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5635f57a4545]
[strallc:2979888] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 05 04:58 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.61e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000322 sec)
[strallc:2979894] *** Process received signal ***
[strallc:2979894] Signal: Floating point exception (8)
[strallc:2979894] Signal code: Invalid floating point operation (7)
[strallc:2979894] Failing at address: 0x7fd028348120
[strallc:2979894] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd02ee42520]
[strallc:2979894] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd028348120]
[strallc:2979894] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd0282c8c1a]
[strallc:2979894] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd0283683e3]
[strallc:2979894] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd028064a13]
[strallc:2979894] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd028120ce5]
[strallc:2979894] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd029ef12c3]
[strallc:2979894] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd029efa7f9]
[strallc:2979894] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd029e9b628]
[strallc:2979894] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd029e9ec2d]
[strallc:2979894] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd029e9eea9]
[strallc:2979894] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd02ff28d23]
[strallc:2979894] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd02ffa948f]
[strallc:2979894] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd02ffb8d75]
[strallc:2979894] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd0388eeda5]
[strallc:2979894] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd0388ef285]
[strallc:2979894] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x56003e350d6e]
[strallc:2979894] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd0300b91cb]
[strallc:2979894] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd0300bf183]
[strallc:2979894] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd0300c1093]
[strallc:2979894] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd0300c1c57]
[strallc:2979894] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x56003e34c8df]
[strallc:2979894] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd02ee29d90]
[strallc:2979894] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd02ee29e40]
[strallc:2979894] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x56003e34c9d5]
[strallc:2979894] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 05 04:58 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.91e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000131 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.22e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.34e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.82e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.02e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.87e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.86e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.91e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.9e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.26e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.17e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000138 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.33e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.86e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.7e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.81e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.83e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.49e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (4.88e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.48e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.4e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.33e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.29e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.28e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.29e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.29e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.29e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.33e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.31e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.31e-05 sec)

Total Time: 0.00176 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 05 04:58 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.33e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000214 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.53e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000174 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.0014 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000145 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00138 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000131 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000338 sec)

Total Time: 0.00396 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 05 04:58 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runMaterialBasisUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000319 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (9.87e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (9.26e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000102 sec)

Total Time: 0.00072 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 05 04:58 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runReadDataUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (8.08e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.82e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.25e-05 sec)
[strallc:2979918] *** Process received signal ***
[strallc:2979918] Signal: Floating point exception (8)
[strallc:2979918] Signal code: Invalid floating point operation (7)
[strallc:2979918] Failing at address: 0x7fc216948120
[strallc:2979918] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc21d442520]
[strallc:2979918] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc216948120]
[strallc:2979918] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc2168c8c1a]
[strallc:2979918] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc2169683e3]
[strallc:2979918] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc216664a13]
[strallc:2979918] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc216720ce5]
[strallc:2979918] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc2184f12c3]
[strallc:2979918] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc2184fa7f9]
[strallc:2979918] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc21849b628]
[strallc:2979918] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc21849ec2d]
[strallc:2979918] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc21849eea9]
[strallc:2979918] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc21df96d23]
[strallc:2979918] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc21e50148f]
[strallc:2979918] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc21e510d75]
[strallc:2979918] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc226e10da5]
[strallc:2979918] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc226e11285]
[strallc:2979918] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x564b056aa8f7]
[strallc:2979918] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc226ddd1cb]
[strallc:2979918] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc226de3183]
[strallc:2979918] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc226de5093]
[strallc:2979918] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc226de5c57]
[strallc:2979918] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests(main+0x4f)[0x564b056a657f]
[strallc:2979918] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc21d429d90]
[strallc:2979918] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc21d429e40]
[strallc:2979918] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ReadDataUnitTests(_start+0x25)[0x564b056a6675]
[strallc:2979918] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 05 04:58 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

[strallc:2979924] *** Process received signal ***
[strallc:2979924] Signal: Floating point exception (8)
[strallc:2979924] Signal code: Invalid floating point operation (7)
[strallc:2979924] Failing at address: 0x7f02f5348120
[strallc:2979924] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f02fbe42520]
[strallc:2979924] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f02f5348120]
[strallc:2979924] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f02f52c8c1a]
[strallc:2979924] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f02f53683e3]
[strallc:2979924] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f02f5064a13]
[strallc:2979924] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f02f5120ce5]
[strallc:2979924] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f02f6ef12c3]
[strallc:2979924] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f02f6efa7f9]
[strallc:2979924] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f02f6e9b628]
[strallc:2979924] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f02f6e9ec2d]
[strallc:2979924] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f02f6e9eea9]
[strallc:2979924] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f02fc4afd23]
[strallc:2979924] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f02fcf7848f]
[strallc:2979924] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f02fcf87d75]
[strallc:2979924] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f030581bda5]
[strallc:2979924] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f030581c285]
[strallc:2979924] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x55635ea72b84]
[strallc:2979924] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f02fcfe01cb]
[strallc:2979924] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f02fcfe6183]
[strallc:2979924] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f02fcfe8093]
[strallc:2979924] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f02fcfe8c57]
[strallc:2979924] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55635ea703df]
[strallc:2979924] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f02fbe29d90]
[strallc:2979924] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f02fbe29e40]
[strallc:2979924] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55635ea704d5]
[strallc:2979924] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 05 04:58 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElementUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.29e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.71e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.95e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.57e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.58e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.22e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (7.45e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.64e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.93e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (4.35e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (6.16e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.65e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.74e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000188 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000194 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.63e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.2e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.88e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.83e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.5e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000147 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (6.4e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (4.1e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.85e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.51e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.93e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.6e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (8.29e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.12e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.21e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.92e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (5.05e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.47e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.97e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.04e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.58e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.23e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.73e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.38e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.62e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.37e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (7.2e-05 sec)
[strallc:2979931] *** Process received signal ***
[strallc:2979931] Signal: Floating point exception (8)
[strallc:2979931] Signal code: Invalid floating point operation (7)
[strallc:2979931] Failing at address: 0x7fe4ee948120
[strallc:2979931] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe4fe242520]
[strallc:2979931] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe4ee948120]
[strallc:2979931] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe4ee8c8c1a]
[strallc:2979931] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe4ee9683e3]
[strallc:2979931] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe4ee664a13]
[strallc:2979931] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe4ee720ce5]
[strallc:2979931] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe4f00f12c3]
[strallc:2979931] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe4f00fa7f9]
[strallc:2979931] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe4f009b628]
[strallc:2979931] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe4f009ec2d]
[strallc:2979931] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe4f009eea9]
[strallc:2979931] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe4fe492d23]
[strallc:2979931] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe4fed4e48f]
[strallc:2979931] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe4fed5dd75]
[strallc:2979931] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe4ff0e3da5]
[strallc:2979931] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe4ff0e4285]
[strallc:2979931] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5636b60bd788]
[strallc:2979931] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe4fef891cb]
[strallc:2979931] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe4fef8f183]
[strallc:2979931] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe4fef91093]
[strallc:2979931] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe4fef91c57]
[strallc:2979931] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests(main+0x4f)[0x5636b6093e9f]
[strallc:2979931] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe4fe229d90]
[strallc:2979931] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe4fe229e40]
[strallc:2979931] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElementUnitTests(_start+0x25)[0x5636b6093f95]
[strallc:2979931] *** End of error message ***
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
"runElementUnitTests" end time: Nov 05 04:58 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000399 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (9.35e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.09e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (8.61e-06 sec)

Total Time: 0.000641 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 05 04:58 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runTensorNormUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000259 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.96e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (7.05e-05 sec)

Total Time: 0.000514 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 05 04:58 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.98e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.41e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.49e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.61e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.71e-06 sec)

Total Time: 0.000125 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 05 04:58 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runThermostaticUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.00015 sec)
[strallc:2979955] *** Process received signal ***
[strallc:2979955] Signal: Floating point exception (8)
[strallc:2979955] Signal code: Invalid floating point operation (7)
[strallc:2979955] Failing at address: 0x7f42d4d48120
[strallc:2979955] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f42db842520]
[strallc:2979955] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f42d4d48120]
[strallc:2979955] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f42d4cc8c1a]
[strallc:2979955] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f42d4d683e3]
[strallc:2979955] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f42d4a64a13]
[strallc:2979955] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f42d4b20ce5]
[strallc:2979955] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f42d68f12c3]
[strallc:2979955] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f42d68fa7f9]
[strallc:2979955] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f42d689b628]
[strallc:2979955] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f42d689ec2d]
[strallc:2979955] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f42d689eea9]
[strallc:2979955] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f42dc373d23]
[strallc:2979955] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f42dc3e848f]
[strallc:2979955] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f42dc3f7d75]
[strallc:2979955] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f42e530fda5]
[strallc:2979955] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f42e5310285]
[strallc:2979955] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5640d5f6ac58]
[strallc:2979955] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f42e52dc1cb]
[strallc:2979955] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f42e52e2183]
[strallc:2979955] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f42e52e4093]
[strallc:2979955] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f42e52e4c57]
[strallc:2979955] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5640d5f5a1ef]
[strallc:2979955] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f42db829d90]
[strallc:2979955] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f42db829e40]
[strallc:2979955] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5640d5f5a2e5]
[strallc:2979955] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 05 04:58 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElastostaticUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.51e-06)

Running unit tests ...

[strallc:2979961] *** Process received signal ***
[strallc:2979961] Signal: Floating point exception (8)
[strallc:2979961] Signal code: Invalid floating point operation (7)
[strallc:2979961] Failing at address: 0x7f0ba6548120
[strallc:2979961] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0bad042520]
[strallc:2979961] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0ba6548120]
[strallc:2979961] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0ba64c8c1a]
[strallc:2979961] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0ba65683e3]
[strallc:2979961] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0ba6264a13]
[strallc:2979961] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0ba6320ce5]
[strallc:2979961] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0ba80f12c3]
[strallc:2979961] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0ba80fa7f9]
[strallc:2979961] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0ba809b628]
[strallc:2979961] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0ba809ec2d]
[strallc:2979961] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0ba809eea9]
[strallc:2979961] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0bad6afd23]
[strallc:2979961] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0bae15848f]
[strallc:2979961] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0bae167d75]
[strallc:2979961] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0bb69fbda5]
[strallc:2979961] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0bb69fc285]
[strallc:2979961] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5588fce55323]
[strallc:2979961] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0bae1e01cb]
[strallc:2979961] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0bae1e6183]
[strallc:2979961] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0bae1e8093]
[strallc:2979961] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0bae1e8c57]
[strallc:2979961] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5588fce4511f]
[strallc:2979961] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0bad029d90]
[strallc:2979961] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0bad029e40]
[strallc:2979961] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5588fce45215]
[strallc:2979961] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 05 04:58 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

[strallc:2979967] *** Process received signal ***
[strallc:2979967] Signal: Floating point exception (8)
[strallc:2979967] Signal code: Invalid floating point operation (7)
[strallc:2979967] Failing at address: 0x7f70e5748120
[strallc:2979967] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f70ec242520]
[strallc:2979967] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f70e5748120]
[strallc:2979967] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f70e56c8c1a]
[strallc:2979967] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f70e57683e3]
[strallc:2979967] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f70e5464a13]
[strallc:2979967] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f70e5520ce5]
[strallc:2979967] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f70e72f12c3]
[strallc:2979967] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f70e72fa7f9]
[strallc:2979967] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f70e729b628]
[strallc:2979967] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f70e729ec2d]
[strallc:2979967] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f70e729eea9]
[strallc:2979967] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f70ec8afd23]
[strallc:2979967] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f70ed35848f]
[strallc:2979967] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f70ed367d75]
[strallc:2979967] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f70f5bf1da5]
[strallc:2979967] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f70f5bf2285]
[strallc:2979967] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x559b5a6022b3]
[strallc:2979967] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f70ed3e01cb]
[strallc:2979967] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f70ed3e6183]
[strallc:2979967] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f70ed3e8093]
[strallc:2979967] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f70ed3e8c57]
[strallc:2979967] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x559b5a5ed95f]
[strallc:2979967] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f70ec229d90]
[strallc:2979967] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f70ec229e40]
[strallc:2979967] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x559b5a5eda55]
[strallc:2979967] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 05 04:58 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runThermoelasticUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

[strallc:2979973] *** Process received signal ***
[strallc:2979973] Signal: Floating point exception (8)
[strallc:2979973] Signal code: Invalid floating point operation (7)
[strallc:2979973] Failing at address: 0x7feda5b48120
[strallc:2979973] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fedac642520]
[strallc:2979973] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7feda5b48120]
[strallc:2979973] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7feda5ac8c1a]
[strallc:2979973] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7feda5b683e3]
[strallc:2979973] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7feda5864a13]
[strallc:2979973] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7feda5920ce5]
[strallc:2979973] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7feda76f12c3]
[strallc:2979973] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7feda76fa7f9]
[strallc:2979973] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7feda769b628]
[strallc:2979973] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7feda769ec2d]
[strallc:2979973] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7feda769eea9]
[strallc:2979973] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fedad734d23]
[strallc:2979973] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fedad7a948f]
[strallc:2979973] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fedad7b8d75]
[strallc:2979973] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fedb60f3540]
[strallc:2979973] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x556ec6f62c89]
[strallc:2979973] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fedad8b91cb]
[strallc:2979973] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fedad8bf183]
[strallc:2979973] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fedad8c1093]
[strallc:2979973] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fedad8c1c57]
[strallc:2979973] [20] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x556ec6f5f90f]
[strallc:2979973] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fedac629d90]
[strallc:2979973] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fedac629e40]
[strallc:2979973] [23] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x556ec6f5fa05]
[strallc:2979973] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 05 04:58 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runAugLagStressUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.75e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.28e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.31e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.78e-05 sec)
[strallc:2979979] *** Process received signal ***
[strallc:2979979] Signal: Floating point exception (8)
[strallc:2979979] Signal code: Invalid floating point operation (7)
[strallc:2979979] Failing at address: 0x7fe546148120
[strallc:2979979] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe54c842520]
[strallc:2979979] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe546148120]
[strallc:2979979] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe5460c8c1a]
[strallc:2979979] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe5461683e3]
[strallc:2979979] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe545e64a13]
[strallc:2979979] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe545f20ce5]
[strallc:2979979] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe5472f12c3]
[strallc:2979979] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe5472fa7f9]
[strallc:2979979] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe54729b628]
[strallc:2979979] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe54729ec2d]
[strallc:2979979] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe54729eea9]
[strallc:2979979] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe54d396d23]
[strallc:2979979] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe54e09148f]
[strallc:2979979] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe54e0a0d75]
[strallc:2979979] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe5569cada5]
[strallc:2979979] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe5569cb285]
[strallc:2979979] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f1e277a138]
[strallc:2979979] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe54e1e01cb]
[strallc:2979979] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe54e1e6183]
[strallc:2979979] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe54e1e8093]
[strallc:2979979] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe54e1e8c57]
[strallc:2979979] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f1e277079f]
[strallc:2979979] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe54c829d90]
[strallc:2979979] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe54c829e40]
[strallc:2979979] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f1e2770895]
[strallc:2979979] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 05 04:58 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElectrostaticsUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.88e-06)

Running unit tests ...

[strallc:2979985] *** Process received signal ***
[strallc:2979985] Signal: Floating point exception (8)
[strallc:2979985] Signal code: Invalid floating point operation (7)
[strallc:2979985] Failing at address: 0x7ff86d148120
[strallc:2979985] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff873c42520]
[strallc:2979985] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff86d148120]
[strallc:2979985] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff86d0c8c1a]
[strallc:2979985] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff86d1683e3]
[strallc:2979985] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff86ce64a13]
[strallc:2979985] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff86cf20ce5]
[strallc:2979985] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff86ecf12c3]
[strallc:2979985] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff86ecfa7f9]
[strallc:2979985] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff86ec9b628]
[strallc:2979985] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff86ec9ec2d]
[strallc:2979985] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff86ec9eea9]
[strallc:2979985] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff874396d23]
[strallc:2979985] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff874d2048f]
[strallc:2979985] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff874d2fd75]
[strallc:2979985] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff87d65cda5]
[strallc:2979985] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff87d65d285]
[strallc:2979985] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557273b79748]
[strallc:2979985] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff87d5021cb]
[strallc:2979985] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff87d508183]
[strallc:2979985] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff87d50a093]
[strallc:2979985] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff87d50ac57]
[strallc:2979985] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x557273b7490f]
[strallc:2979985] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff873c29d90]
[strallc:2979985] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff873c29e40]
[strallc:2979985] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x557273b74a05]
[strallc:2979985] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 05 04:58 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElectroelasticUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.07e-06)

Running unit tests ...

[strallc:2979991] *** Process received signal ***
[strallc:2979991] Signal: Floating point exception (8)
[strallc:2979991] Signal code: Invalid floating point operation (7)
[strallc:2979991] Failing at address: 0x7f30b3548120
[strallc:2979991] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f30ba042520]
[strallc:2979991] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f30b3548120]
[strallc:2979991] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f30b34c8c1a]
[strallc:2979991] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f30b35683e3]
[strallc:2979991] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f30b3264a13]
[strallc:2979991] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f30b3320ce5]
[strallc:2979991] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f30b50f12c3]
[strallc:2979991] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f30b50fa7f9]
[strallc:2979991] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f30b509b628]
[strallc:2979991] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f30b509ec2d]
[strallc:2979991] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f30b509eea9]
[strallc:2979991] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f30ba785d23]
[strallc:2979991] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f30bb10148f]
[strallc:2979991] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f30bb110d75]
[strallc:2979991] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f30c3a39da5]
[strallc:2979991] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f30c3a3a285]
[strallc:2979991] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x556e38e3bed3]
[strallc:2979991] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f30c38df1cb]
[strallc:2979991] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f30c38e5183]
[strallc:2979991] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f30c38e7093]
[strallc:2979991] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f30c38e7c57]
[strallc:2979991] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x556e38e39f5f]
[strallc:2979991] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f30ba029d90]
[strallc:2979991] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f30ba029e40]
[strallc:2979991] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x556e38e3a055]
[strallc:2979991] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 05 04:58 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

[strallc:2979997] *** Process received signal ***
[strallc:2979997] Signal: Floating point exception (8)
[strallc:2979997] Signal code: Invalid floating point operation (7)
[strallc:2979997] Failing at address: 0x7fb6d4f48120
[strallc:2979997] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb6dba42520]
[strallc:2979997] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb6d4f48120]
[strallc:2979997] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb6d4ec8c1a]
[strallc:2979997] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb6d4f683e3]
[strallc:2979997] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb6d4c64a13]
[strallc:2979997] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb6d4d20ce5]
[strallc:2979997] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb6d6af12c3]
[strallc:2979997] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb6d6afa7f9]
[strallc:2979997] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb6d6a9b628]
[strallc:2979997] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb6d6a9ec2d]
[strallc:2979997] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb6d6a9eea9]
[strallc:2979997] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb6dcb34d23]
[strallc:2979997] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb6dcba948f]
[strallc:2979997] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb6dcbb8d75]
[strallc:2979997] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fb6e5500540]
[strallc:2979997] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55a6f8590562]
[strallc:2979997] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb6dccb91cb]
[strallc:2979997] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb6dccbf183]
[strallc:2979997] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb6dccc1093]
[strallc:2979997] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb6dccc1c57]
[strallc:2979997] [20] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55a6f858e84f]
[strallc:2979997] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb6dba29d90]
[strallc:2979997] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb6dba29e40]
[strallc:2979997] [23] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55a6f858e945]
[strallc:2979997] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 05 04:58 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.36e-06)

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
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000040 s

TachoSolver: Release
====================
[Passed] (0.000537 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000158 sec)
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
[strallc:2980003] *** Process received signal ***
[strallc:2980003] Signal: Floating point exception (8)
[strallc:2980003] Signal code: Invalid floating point operation (7)
[strallc:2980003] Failing at address: 0x7ff190d48120
[strallc:2980003] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff197042520]
[strallc:2980003] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff190d48120]
[strallc:2980003] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff190cc8c1a]
[strallc:2980003] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff190d683e3]
[strallc:2980003] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff190a64a13]
[strallc:2980003] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff190b20ce5]
[strallc:2980003] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff191ef12c3]
[strallc:2980003] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff191efa7f9]
[strallc:2980003] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff191e9b628]
[strallc:2980003] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff191e9ec2d]
[strallc:2980003] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff191e9eea9]
[strallc:2980003] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff198134d23]
[strallc:2980003] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff1981a948f]
[strallc:2980003] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff1981b8d75]
[strallc:2980003] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff1a176cda5]
[strallc:2980003] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff1a176d285]
[strallc:2980003] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5611a2a9fb56]
[strallc:2980003] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff1982b91cb]
[strallc:2980003] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff1982bf183]
[strallc:2980003] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff1982c1093]
[strallc:2980003] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff1982c1c57]
[strallc:2980003] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5611a2a91fff]
[strallc:2980003] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff197029d90]
[strallc:2980003] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff197029e40]
[strallc:2980003] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5611a2a920f5]
[strallc:2980003] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 05 04:58 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 05 04:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000193 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.9e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000109 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.21e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.39e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.16e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.97e-05 sec)
[strallc:2980009] *** Process received signal ***
[strallc:2980009] Signal: Floating point exception (8)
[strallc:2980009] Signal code: Invalid floating point operation (7)
[strallc:2980009] Failing at address: 0x7f0b20748120
[strallc:2980009] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b26e42520]
[strallc:2980009] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0b20748120]
[strallc:2980009] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0b206c8c1a]
[strallc:2980009] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0b207683e3]
[strallc:2980009] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0b20464a13]
[strallc:2980009] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0b20520ce5]
[strallc:2980009] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0b218f12c3]
[strallc:2980009] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0b218fa7f9]
[strallc:2980009] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0b2189b628]
[strallc:2980009] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0b2189ec2d]
[strallc:2980009] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0b2189eea9]
[strallc:2980009] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b2865bd23]
[strallc:2980009] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b286d048f]
[strallc:2980009] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b286dfd75]
[strallc:2980009] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0b31021da5]
[strallc:2980009] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b31022285]
[strallc:2980009] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55eac8f17c98]
[strallc:2980009] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b287e01cb]
[strallc:2980009] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b287e6183]
[strallc:2980009] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b287e8093]
[strallc:2980009] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b287e8c57]
[strallc:2980009] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55eac8f0ee1f]
[strallc:2980009] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b26e29d90]
[strallc:2980009] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b26e29e40]
[strallc:2980009] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55eac8f0ef15]
[strallc:2980009] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 05 04:59 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.29e-06)

Running unit tests ...

[strallc:2980015] *** Process received signal ***
[strallc:2980015] Signal: Floating point exception (8)
[strallc:2980015] Signal code: Invalid floating point operation (7)
[strallc:2980015] Failing at address: 0x7f410c748120
[strallc:2980015] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4112e42520]
[strallc:2980015] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f410c748120]
[strallc:2980015] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f410c6c8c1a]
[strallc:2980015] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f410c7683e3]
[strallc:2980015] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f410c464a13]
[strallc:2980015] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f410c520ce5]
[strallc:2980015] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f410d8f12c3]
[strallc:2980015] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f410d8fa7f9]
[strallc:2980015] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f410d89b628]
[strallc:2980015] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f410d89ec2d]
[strallc:2980015] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f410d89eea9]
[strallc:2980015] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4113f26d23]
[strallc:2980015] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f411463248f]
[strallc:2980015] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4114641d75]
[strallc:2980015] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f411cee8da5]
[strallc:2980015] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f411cee9285]
[strallc:2980015] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x564ae171780f]
[strallc:2980015] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4113fe01cb]
[strallc:2980015] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4113fe6183]
[strallc:2980015] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4113fe8093]
[strallc:2980015] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4113fe8c57]
[strallc:2980015] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x564ae1713d5f]
[strallc:2980015] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4112e29d90]
[strallc:2980015] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4112e29e40]
[strallc:2980015] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x564ae1713e55]
[strallc:2980015] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 05 04:59 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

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
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000038 s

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
             total time spent:                                  0.000010 s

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
[Passed] (0.00744 sec)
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
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000009 s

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
[Passed] (0.00407 sec)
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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000106 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000018 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000090 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000021 s
             total time spent:                                  0.000022 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000022 s
             total time spent:                                  0.000023 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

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
             time for numeric solve:                            0.000022 s
             total time spent:                                  0.000023 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000053 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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
[Passed] (0.0389 sec)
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
[Passed] (0.00445 sec)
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
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000020 s

TachoSolver: Release
====================
[Passed] (0.00411 sec)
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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000031 s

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
[Passed] (0.0191 sec)

Total Time: 0.0782 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 05 04:59 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.48e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.82e-05 sec)
[strallc:2980027] *** Process received signal ***
[strallc:2980027] Signal: Floating point exception (8)
[strallc:2980027] Signal code: Invalid floating point operation (7)
[strallc:2980027] Failing at address: 0x7f31f5348120
[strallc:2980027] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f31fbe42520]
[strallc:2980027] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f31f5348120]
[strallc:2980027] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f31f52c8c1a]
[strallc:2980027] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f31f53683e3]
[strallc:2980027] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f31f5064a13]
[strallc:2980027] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f31f5120ce5]
[strallc:2980027] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f31f6ef12c3]
[strallc:2980027] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f31f6efa7f9]
[strallc:2980027] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f31f6e9b628]
[strallc:2980027] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f31f6e9ec2d]
[strallc:2980027] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f31f6e9eea9]
[strallc:2980027] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f31fc4afd23]
[strallc:2980027] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f31fcf5848f]
[strallc:2980027] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f31fcf67d75]
[strallc:2980027] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f32057f1da5]
[strallc:2980027] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f32057f2285]
[strallc:2980027] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x564b69ef974b]
[strallc:2980027] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f31fcfe01cb]
[strallc:2980027] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f31fcfe6183]
[strallc:2980027] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f31fcfe8093]
[strallc:2980027] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f31fcfe8c57]
[strallc:2980027] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x564b69ee929f]
[strallc:2980027] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f31fbe29d90]
[strallc:2980027] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f31fbe29e40]
[strallc:2980027] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x564b69ee9395]
[strallc:2980027] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 05 04:59 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.86e-06)

Running unit tests ...

[strallc:2980033] *** Process received signal ***
[strallc:2980033] Signal: Floating point exception (8)
[strallc:2980033] Signal code: Invalid floating point operation (7)
[strallc:2980033] Failing at address: 0x7f697e148120
[strallc:2980033] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6984c42520]
[strallc:2980033] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f697e148120]
[strallc:2980033] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f697e0c8c1a]
[strallc:2980033] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f697e1683e3]
[strallc:2980033] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f697de64a13]
[strallc:2980033] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f697df20ce5]
[strallc:2980033] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f697fcf12c3]
[strallc:2980033] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f697fcfa7f9]
[strallc:2980033] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f697fc9b628]
[strallc:2980033] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f697fc9ec2d]
[strallc:2980033] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7f697fc9eea9]
[strallc:2980033] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6985796d23]
[strallc:2980033] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f698e6a648f]
[strallc:2980033] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f698e6b5d75]
[strallc:2980033] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f698e785da5]
[strallc:2980033] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f698e786285]
[strallc:2980033] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b6de6e5888]
[strallc:2980033] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f698e7521cb]
[strallc:2980033] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f698e758183]
[strallc:2980033] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f698e75a093]
[strallc:2980033] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f698e75ac57]
[strallc:2980033] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55b6de6c7aef]
[strallc:2980033] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6984c29d90]
[strallc:2980033] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6984c29e40]
[strallc:2980033] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55b6de6c7be5]
[strallc:2980033] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 05 04:59 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:2980039] *** Process received signal ***
[strallc:2980039] Signal: Floating point exception (8)
[strallc:2980039] Signal code: Invalid floating point operation (7)
[strallc:2980039] Failing at address: 0x7fc52cf48120
[strallc:2980039] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc533642520]
[strallc:2980039] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc52cf48120]
[strallc:2980039] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc52cec8c1a]
[strallc:2980039] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc52cf683e3]
[strallc:2980039] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc52cc64a13]
[strallc:2980039] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc52cd20ce5]
[strallc:2980039] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc52e0f12c3]
[strallc:2980039] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc52e0fa7f9]
[strallc:2980039] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc52e09b628]
[strallc:2980039] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc52e09ec2d]
[strallc:2980039] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-k7bbgij66uhucqcsbhjjfdmdsebxzrjx/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc52e09eea9]
[strallc:2980039] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc53418ad23]
[strallc:2980039] [12] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc53470148f]
[strallc:2980039] [13] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc534710d75]
[strallc:2980039] [14] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc53d73bda5]
[strallc:2980039] [15] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc53d73c285]
[strallc:2980039] [16] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55e036ab8033]
[strallc:2980039] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc53d7081cb]
[strallc:2980039] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc53d70e183]
[strallc:2980039] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc53d710093]
[strallc:2980039] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wfnd6xjoc24utogbstby6bgltoaisev3/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc53d710c57]
[strallc:2980039] [21] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55e036aafbef]
[strallc:2980039] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc533629d90]
[strallc:2980039] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc533629e40]
[strallc:2980039] [24] /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55e036aafce5]
[strallc:2980039] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 05 04:59 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runTachoSolverUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.95e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.5315e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.455e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000062 s

ExternalInterface:: factorize time 8.1019e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000042 s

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

tacho:: solve time (10) = 0.000207335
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

tacho:: solve time (10) = 0.000168796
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

ExternalInterface:: analyze time 1.0964e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.508e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000039 s

ExternalInterface:: factorize time 5.2076e-05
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

tacho:: solve time (10) = 0.000171951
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

tacho:: solve time (10) = 0.00016584
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00108 sec)

Total Time: 0.00115 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 05 04:59 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests
"runMeshMapUnitTests" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.77e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0105 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.014 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00452 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00175 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00618 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.01e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.49e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00396 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00355 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00326 sec)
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
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00368 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.0035 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00125 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00362 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.09 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

Total Time: 8.39 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[499,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.65 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 05 04:59 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-34htjnz/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 05 04:59 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.3e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.5e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (6e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1.2e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (6e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.5e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000147 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (5.3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.2e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.5e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.8e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000803 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 05 04:59 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 05 04:59 MST
