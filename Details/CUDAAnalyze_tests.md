Start testing: Dec 07 06:45 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.69e-06)

Running unit tests ...

[strallc:848869] *** Process received signal ***
[strallc:848869] Signal: Floating point exception (8)
[strallc:848869] Signal code: Invalid floating point operation (7)
[strallc:848869] Failing at address: 0x7f4b62548120
[strallc:848869] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4bca442520]
[strallc:848869] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4b62548120]
[strallc:848869] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4b624c8c1a]
[strallc:848869] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4b625683e3]
[strallc:848869] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4b62264a13]
[strallc:848869] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4b62320ce5]
[strallc:848869] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4bb40b52c3]
[strallc:848869] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4bb40be7f9]
[strallc:848869] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4bb405f628]
[strallc:848869] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4bb4062c2d]
[strallc:848869] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4bb4062ea9]
[strallc:848869] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4bcafddd23]
[strallc:848869] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4bcb749b0f]
[strallc:848869] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4bcb7593e5]
[strallc:848869] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4becc0135d]
[strallc:848869] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4becc01585]
[strallc:848869] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests64_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_1764140f_84085118createSquareMatrixEv+0xfa)[0x561d9151e94a]
[strallc:848869] [17] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x561d915201bd]
[strallc:848869] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4beca7125b]
[strallc:848869] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4beca77223]
[strallc:848869] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4beca79133]
[strallc:848869] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4beca79cf7]
[strallc:848869] [22] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x561d914ea35f]
[strallc:848869] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4bca429d90]
[strallc:848869] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4bca429e40]
[strallc:848869] [25] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x561d914ea565]
[strallc:848869] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 07 06:45 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runBLASUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.64e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000175 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.17e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.662 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.61e-05 sec)
[strallc:848881] *** Process received signal ***
[strallc:848881] Signal: Floating point exception (8)
[strallc:848881] Signal code: Invalid floating point operation (7)
[strallc:848881] Failing at address: 0x7fca5a148120
[strallc:848881] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcad9e42520]
[strallc:848881] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fca5a148120]
[strallc:848881] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fca5a0c8c1a]
[strallc:848881] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fca5a1683e3]
[strallc:848881] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fca59e64a13]
[strallc:848881] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fca59f20ce5]
[strallc:848881] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fca834b52c3]
[strallc:848881] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fca834be7f9]
[strallc:848881] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fca8345f628]
[strallc:848881] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fca83462c2d]
[strallc:848881] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fca83462ea9]
[strallc:848881] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcada596d23]
[strallc:848881] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcadf149b0f]
[strallc:848881] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcadf1593e5]
[strallc:848881] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcae504535d]
[strallc:848881] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcae5045585]
[strallc:848881] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5611e912eda8]
[strallc:848881] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcae4fe825b]
[strallc:848881] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcae4fee223]
[strallc:848881] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcae4ff0133]
[strallc:848881] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcae4ff0cf7]
[strallc:848881] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BLASUnitTests(main+0x4f)[0x5611e912d08f]
[strallc:848881] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcad9e29d90]
[strallc:848881] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcad9e29e40]
[strallc:848881] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BLASUnitTests(_start+0x25)[0x5611e912d295]
[strallc:848881] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.76 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 07 06:45 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElectroThermalUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.36e-06)

Running unit tests ...

[strallc:848893] *** Process received signal ***
[strallc:848893] Signal: Floating point exception (8)
[strallc:848893] Signal code: Invalid floating point operation (7)
[strallc:848893] Failing at address: 0x7f8075548120
[strallc:848893] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f80dd442520]
[strallc:848893] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8075548120]
[strallc:848893] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f80754c8c1a]
[strallc:848893] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f80755683e3]
[strallc:848893] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8075264a13]
[strallc:848893] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8075320ce5]
[strallc:848893] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f80c70b52c3]
[strallc:848893] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f80c70be7f9]
[strallc:848893] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f80c705f628]
[strallc:848893] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f80c7062c2d]
[strallc:848893] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f80c7062ea9]
[strallc:848893] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f80ddb96d23]
[strallc:848893] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f80ddf70b0f]
[strallc:848893] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f80ddf803e5]
[strallc:848893] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f80ffad435d]
[strallc:848893] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f80ffad4585]
[strallc:848893] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55fb780b90a2]
[strallc:848893] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f80ffa7725b]
[strallc:848893] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f80ffa7d223]
[strallc:848893] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f80ffa7f133]
[strallc:848893] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f80ffa7fcf7]
[strallc:848893] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55fb780b12ef]
[strallc:848893] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f80dd429d90]
[strallc:848893] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f80dd429e40]
[strallc:848893] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55fb780b14f5]
[strallc:848893] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 07 06:45 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.56e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000301 sec)
[strallc:848905] *** Process received signal ***
[strallc:848905] Signal: Floating point exception (8)
[strallc:848905] Signal code: Invalid floating point operation (7)
[strallc:848905] Failing at address: 0x7fdb82948120
[strallc:848905] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdbea842520]
[strallc:848905] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdb82948120]
[strallc:848905] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdb828c8c1a]
[strallc:848905] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdb829683e3]
[strallc:848905] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdb82664a13]
[strallc:848905] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdb82720ce5]
[strallc:848905] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdbd44b52c3]
[strallc:848905] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdbd44be7f9]
[strallc:848905] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdbd445f628]
[strallc:848905] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdbd4462c2d]
[strallc:848905] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdbd4462ea9]
[strallc:848905] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdbeaf96d23]
[strallc:848905] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdbeb390b0f]
[strallc:848905] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdbeb3a03e5]
[strallc:848905] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fdc0cf2e35d]
[strallc:848905] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdc0cf2e585]
[strallc:848905] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55dbaf973408]
[strallc:848905] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdc0ced125b]
[strallc:848905] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdc0ced7223]
[strallc:848905] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdc0ced9133]
[strallc:848905] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdc0ced9cf7]
[strallc:848905] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55dbaf96a8ff]
[strallc:848905] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdbea829d90]
[strallc:848905] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdbea829e40]
[strallc:848905] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55dbaf96ab05]
[strallc:848905] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 07 06:45 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.34e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000158 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000105 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.85e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.69e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.38e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.25e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.2e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.28e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.71e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.26e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.04e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000106 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.04e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.47e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.47e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.4e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.28e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)

Total Time: 0.00147 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 07 06:45 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000367 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.34e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000246 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000989 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000157 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000979 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000114 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000428 sec)

Total Time: 0.00351 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 07 06:45 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runMaterialBasisUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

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

[Passed] (5.44e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000153 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.000638 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 07 06:45 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runReadDataUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.08e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.01e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.94e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.25e-05 sec)
[strallc:848953] *** Process received signal ***
[strallc:848953] Signal: Floating point exception (8)
[strallc:848953] Signal code: Invalid floating point operation (7)
[strallc:848953] Failing at address: 0x7efd07348120
[strallc:848953] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efd6f242520]
[strallc:848953] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efd07348120]
[strallc:848953] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efd072c8c1a]
[strallc:848953] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efd073683e3]
[strallc:848953] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efd07064a13]
[strallc:848953] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efd07120ce5]
[strallc:848953] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efd58eb52c3]
[strallc:848953] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efd58ebe7f9]
[strallc:848953] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efd58e5f628]
[strallc:848953] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efd58e62c2d]
[strallc:848953] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7efd58e62ea9]
[strallc:848953] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7efd6fdddd23]
[strallc:848953] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efd70549b0f]
[strallc:848953] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efd705593e5]
[strallc:848953] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7efd9196935d]
[strallc:848953] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efd91969585]
[strallc:848953] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55bdf06f93c7]
[strallc:848953] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efd9190c25b]
[strallc:848953] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efd91912223]
[strallc:848953] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efd91914133]
[strallc:848953] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efd91914cf7]
[strallc:848953] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ReadDataUnitTests(main+0x4f)[0x55bdf06f3eef]
[strallc:848953] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efd6f229d90]
[strallc:848953] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efd6f229e40]
[strallc:848953] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ReadDataUnitTests(_start+0x25)[0x55bdf06f40f5]
[strallc:848953] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 07 06:45 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.65e-06)

Running unit tests ...

[strallc:848965] *** Process received signal ***
[strallc:848965] Signal: Floating point exception (8)
[strallc:848965] Signal code: Invalid floating point operation (7)
[strallc:848965] Failing at address: 0x7efd8db48120
[strallc:848965] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efdf5a42520]
[strallc:848965] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efd8db48120]
[strallc:848965] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efd8dac8c1a]
[strallc:848965] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efd8db683e3]
[strallc:848965] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efd8d864a13]
[strallc:848965] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efd8d920ce5]
[strallc:848965] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efddf6b52c3]
[strallc:848965] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efddf6be7f9]
[strallc:848965] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efddf65f628]
[strallc:848965] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efddf662c2d]
[strallc:848965] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7efddf662ea9]
[strallc:848965] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7efdf70c1d23]
[strallc:848965] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efdf6590b0f]
[strallc:848965] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efdf65a03e5]
[strallc:848965] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7efe1816435d]
[strallc:848965] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efe18164585]
[strallc:848965] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55c51ca0ae74]
[strallc:848965] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efdf71c425b]
[strallc:848965] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efdf71ca223]
[strallc:848965] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efdf71cc133]
[strallc:848965] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efdf71cccf7]
[strallc:848965] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55c51ca06eef]
[strallc:848965] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efdf5a29d90]
[strallc:848965] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efdf5a29e40]
[strallc:848965] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55c51ca070f5]
[strallc:848965] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 07 06:45 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElementUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.46e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (5.28e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000125 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.33e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.04e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.03e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.02e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.04e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.39e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.11e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.64e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.89e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.91e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000202 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000176 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.34e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.66e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.54e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.47e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.03e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.7e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.72e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.44e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.32e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.98e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.38e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.62e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.8e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.72e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.82e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.3e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.09e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.11e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.39e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.18e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.09e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.3e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.73e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.33e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.05e-05 sec)
[strallc:848978] *** Process received signal ***
[strallc:848978] Signal: Floating point exception (8)
[strallc:848978] Signal code: Invalid floating point operation (7)
[strallc:848978] Failing at address: 0x7f76acb48120
[strallc:848978] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7736042520]
[strallc:848978] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f76acb48120]
[strallc:848978] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f76acac8c1a]
[strallc:848978] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f76acb683e3]
[strallc:848978] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f76ac864a13]
[strallc:848978] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f76ac920ce5]
[strallc:848978] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f76fe6b52c3]
[strallc:848978] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f76fe6be7f9]
[strallc:848978] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f76fe65f628]
[strallc:848978] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f76fe662c2d]
[strallc:848978] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f76fe662ea9]
[strallc:848978] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7735f96d23]
[strallc:848978] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7736749b0f]
[strallc:848978] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f77367593e5]
[strallc:848978] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f77372e135d]
[strallc:848978] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f77372e1585]
[strallc:848978] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55ce90d8fcb1]
[strallc:848978] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7736e9125b]
[strallc:848978] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7736e97223]
[strallc:848978] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7736e99133]
[strallc:848978] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7736e99cf7]
[strallc:848978] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElementUnitTests(main+0x4f)[0x55ce90d5498f]
[strallc:848978] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7736029d90]
[strallc:848978] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7736029e40]
[strallc:848978] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElementUnitTests(_start+0x25)[0x55ce90d54b95]
[strallc:848978] *** End of error message ***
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
"runElementUnitTests" end time: Dec 07 06:45 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.69e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000264 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.77e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.84e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.82e-06 sec)

Total Time: 0.000413 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 07 06:45 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runTensorNormUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.76e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000333 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000171 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.000752 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 07 06:45 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.51e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.67e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.49e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.53e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.07e-05 sec)

Total Time: 0.000298 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 07 06:45 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runThermostaticUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000159 sec)
[strallc:849026] *** Process received signal ***
[strallc:849026] Signal: Floating point exception (8)
[strallc:849026] Signal code: Invalid floating point operation (7)
[strallc:849026] Failing at address: 0x7f1c21748120
[strallc:849026] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1c89642520]
[strallc:849026] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1c21748120]
[strallc:849026] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1c216c8c1a]
[strallc:849026] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1c217683e3]
[strallc:849026] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1c21464a13]
[strallc:849026] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1c21520ce5]
[strallc:849026] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1c732b52c3]
[strallc:849026] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1c732be7f9]
[strallc:849026] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1c7325f628]
[strallc:849026] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1c73262c2d]
[strallc:849026] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1c73262ea9]
[strallc:849026] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1c89d96d23]
[strallc:849026] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1c8a190b0f]
[strallc:849026] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1c8a1a03e5]
[strallc:849026] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1cabd4d35d]
[strallc:849026] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1cabd4d585]
[strallc:849026] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x555cd0a954f8]
[strallc:849026] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1cabcf025b]
[strallc:849026] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1cabcf6223]
[strallc:849026] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1cabcf8133]
[strallc:849026] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1cabcf8cf7]
[strallc:849026] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermostaticUnitTests(main+0x4f)[0x555cd0a8396f]
[strallc:849026] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1c89629d90]
[strallc:849026] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1c89629e40]
[strallc:849026] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermostaticUnitTests(_start+0x25)[0x555cd0a83b75]
[strallc:849026] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 07 06:45 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElastostaticUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.38e-06)

Running unit tests ...

[strallc:849038] *** Process received signal ***
[strallc:849038] Signal: Floating point exception (8)
[strallc:849038] Signal code: Invalid floating point operation (7)
[strallc:849038] Failing at address: 0x7f7849948120
[strallc:849038] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f78b1842520]
[strallc:849038] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7849948120]
[strallc:849038] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78498c8c1a]
[strallc:849038] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78499683e3]
[strallc:849038] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7849664a13]
[strallc:849038] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7849720ce5]
[strallc:849038] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f789b4b52c3]
[strallc:849038] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f789b4be7f9]
[strallc:849038] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f789b45f628]
[strallc:849038] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f789b462c2d]
[strallc:849038] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f789b462ea9]
[strallc:849038] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f78b1f96d23]
[strallc:849038] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f78b2390b0f]
[strallc:849038] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f78b23a03e5]
[strallc:849038] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f78d3ef935d]
[strallc:849038] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f78d3ef9585]
[strallc:849038] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55c9000fd1f3]
[strallc:849038] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f78d3e9c25b]
[strallc:849038] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f78d3ea2223]
[strallc:849038] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f78d3ea4133]
[strallc:849038] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f78d3ea4cf7]
[strallc:849038] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55c9000eb13f]
[strallc:849038] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f78b1829d90]
[strallc:849038] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f78b1829e40]
[strallc:849038] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55c9000eb345]
[strallc:849038] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 07 06:45 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:849050] *** Process received signal ***
[strallc:849050] Signal: Floating point exception (8)
[strallc:849050] Signal code: Invalid floating point operation (7)
[strallc:849050] Failing at address: 0x7f538f948120
[strallc:849050] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f53f7842520]
[strallc:849050] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f538f948120]
[strallc:849050] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f538f8c8c1a]
[strallc:849050] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f538f9683e3]
[strallc:849050] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f538f664a13]
[strallc:849050] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f538f720ce5]
[strallc:849050] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f53e14b52c3]
[strallc:849050] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f53e14be7f9]
[strallc:849050] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f53e145f628]
[strallc:849050] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f53e1462c2d]
[strallc:849050] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f53e1462ea9]
[strallc:849050] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f53f7f96d23]
[strallc:849050] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f53f8390b0f]
[strallc:849050] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f53f83a03e5]
[strallc:849050] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5419f4535d]
[strallc:849050] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5419f45585]
[strallc:849050] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55ad83509863]
[strallc:849050] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5419ee825b]
[strallc:849050] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5419eee223]
[strallc:849050] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5419ef0133]
[strallc:849050] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5419ef0cf7]
[strallc:849050] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55ad834f5d5f]
[strallc:849050] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f53f7829d90]
[strallc:849050] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f53f7829e40]
[strallc:849050] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55ad834f5f65]
[strallc:849050] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 07 06:45 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runThermoelasticUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

[strallc:849062] *** Process received signal ***
[strallc:849062] Signal: Floating point exception (8)
[strallc:849062] Signal code: Invalid floating point operation (7)
[strallc:849062] Failing at address: 0x7f8730148120
[strallc:849062] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8798042520]
[strallc:849062] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8730148120]
[strallc:849062] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f87300c8c1a]
[strallc:849062] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f87301683e3]
[strallc:849062] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f872fe64a13]
[strallc:849062] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f872ff20ce5]
[strallc:849062] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8781cb52c3]
[strallc:849062] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8781cbe7f9]
[strallc:849062] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8781c5f628]
[strallc:849062] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8781c62c2d]
[strallc:849062] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8781c62ea9]
[strallc:849062] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f87986cbd23]
[strallc:849062] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8798749b0f]
[strallc:849062] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f87987593e5]
[strallc:849062] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f87ba68e605]
[strallc:849062] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x5584ce71d9e4]
[strallc:849062] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f87993c425b]
[strallc:849062] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f87993ca223]
[strallc:849062] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f87993cc133]
[strallc:849062] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f87993cccf7]
[strallc:849062] [20] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5584ce71937f]
[strallc:849062] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8798029d90]
[strallc:849062] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8798029e40]
[strallc:849062] [23] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5584ce719585]
[strallc:849062] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 07 06:45 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runAugLagStressUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000125 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.24e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.86e-05 sec)
[strallc:849076] *** Process received signal ***
[strallc:849076] Signal: Floating point exception (8)
[strallc:849076] Signal code: Invalid floating point operation (7)
[strallc:849076] Failing at address: 0x7f52c6948120
[strallc:849076] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5324c42520]
[strallc:849076] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f52c6948120]
[strallc:849076] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f52c68c8c1a]
[strallc:849076] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f52c69683e3]
[strallc:849076] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f52c6664a13]
[strallc:849076] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f52c6720ce5]
[strallc:849076] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f53146b52c3]
[strallc:849076] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f53146be7f9]
[strallc:849076] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f531465f628]
[strallc:849076] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5314662c2d]
[strallc:849076] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5314662ea9]
[strallc:849076] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5325f96d23]
[strallc:849076] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f532a149b0f]
[strallc:849076] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f532a1593e5]
[strallc:849076] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f535134135d]
[strallc:849076] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5351341585]
[strallc:849076] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55d17372e80e]
[strallc:849076] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f53512e425b]
[strallc:849076] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f53512ea223]
[strallc:849076] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f53512ec133]
[strallc:849076] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f53512eccf7]
[strallc:849076] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55d17371ca6f]
[strallc:849076] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5324c29d90]
[strallc:849076] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5324c29e40]
[strallc:849076] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55d17371cc75]
[strallc:849076] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 07 06:45 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElectrostaticsUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.06e-06)

Running unit tests ...

[strallc:849088] *** Process received signal ***
[strallc:849088] Signal: Floating point exception (8)
[strallc:849088] Signal code: Invalid floating point operation (7)
[strallc:849088] Failing at address: 0x7fb7e4d48120
[strallc:849088] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb84cc42520]
[strallc:849088] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb7e4d48120]
[strallc:849088] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb7e4cc8c1a]
[strallc:849088] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb7e4d683e3]
[strallc:849088] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb7e4a64a13]
[strallc:849088] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb7e4b20ce5]
[strallc:849088] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb8368b52c3]
[strallc:849088] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb8368be7f9]
[strallc:849088] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb83685f628]
[strallc:849088] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb836862c2d]
[strallc:849088] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb836862ea9]
[strallc:849088] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb84d2cbd23]
[strallc:849088] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb84d349b0f]
[strallc:849088] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb84d3593e5]
[strallc:849088] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb86f29c35d]
[strallc:849088] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb86f29c585]
[strallc:849088] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563b8df52b78]
[strallc:849088] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb84dfc425b]
[strallc:849088] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb84dfca223]
[strallc:849088] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb84dfcc133]
[strallc:849088] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb84dfcccf7]
[strallc:849088] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x563b8df4ccaf]
[strallc:849088] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb84cc29d90]
[strallc:849088] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb84cc29e40]
[strallc:849088] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x563b8df4ceb5]
[strallc:849088] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 07 06:45 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElectroelasticUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.68e-07)

Running unit tests ...

[strallc:849100] *** Process received signal ***
[strallc:849100] Signal: Floating point exception (8)
[strallc:849100] Signal code: Invalid floating point operation (7)
[strallc:849100] Failing at address: 0x7f0eea548120
[strallc:849100] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0f52442520]
[strallc:849100] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0eea548120]
[strallc:849100] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0eea4c8c1a]
[strallc:849100] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0eea5683e3]
[strallc:849100] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0eea264a13]
[strallc:849100] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0eea320ce5]
[strallc:849100] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0f3c0b52c3]
[strallc:849100] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0f3c0be7f9]
[strallc:849100] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0f3c05f628]
[strallc:849100] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0f3c062c2d]
[strallc:849100] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0f3c062ea9]
[strallc:849100] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0f52fddd23]
[strallc:849100] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0f53749b0f]
[strallc:849100] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0f537593e5]
[strallc:849100] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0f74c0135d]
[strallc:849100] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0f74c01585]
[strallc:849100] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55bd84b8b960]
[strallc:849100] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0f74a7125b]
[strallc:849100] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0f74a77223]
[strallc:849100] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0f74a79133]
[strallc:849100] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0f74a79cf7]
[strallc:849100] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55bd84b888ff]
[strallc:849100] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0f52429d90]
[strallc:849100] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0f52429e40]
[strallc:849100] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55bd84b88b05]
[strallc:849100] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 07 06:45 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

[strallc:849112] *** Process received signal ***
[strallc:849112] Signal: Floating point exception (8)
[strallc:849112] Signal code: Invalid floating point operation (7)
[strallc:849112] Failing at address: 0x7f8713d48120
[strallc:849112] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f877bc42520]
[strallc:849112] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8713d48120]
[strallc:849112] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8713cc8c1a]
[strallc:849112] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8713d683e3]
[strallc:849112] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8713a64a13]
[strallc:849112] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8713b20ce5]
[strallc:849112] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f87658b52c3]
[strallc:849112] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f87658be7f9]
[strallc:849112] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f876585f628]
[strallc:849112] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8765862c2d]
[strallc:849112] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8765862ea9]
[strallc:849112] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f877c2cbd23]
[strallc:849112] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f877c349b0f]
[strallc:849112] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f877c3593e5]
[strallc:849112] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f879e276605]
[strallc:849112] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x55c885f177c3]
[strallc:849112] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f877cfc425b]
[strallc:849112] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f877cfca223]
[strallc:849112] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f877cfcc133]
[strallc:849112] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f877cfcccf7]
[strallc:849112] [20] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55c885f144cf]
[strallc:849112] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f877bc29d90]
[strallc:849112] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f877bc29e40]
[strallc:849112] [23] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55c885f146d5]
[strallc:849112] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 07 06:45 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 07 06:45 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.44e-06)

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
             time for copying A into supernodes:                0.000079 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000123 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000066 s

TachoSolver: Release
====================
[Passed] (0.000986 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000315 sec)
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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000026 s

TachoSolver: Release
====================
[Passed] (0.000515 sec)
[strallc:849124] *** Process received signal ***
[strallc:849124] Signal: Floating point exception (8)
[strallc:849124] Signal code: Invalid floating point operation (7)
[strallc:849124] Failing at address: 0x7fc5c5948120
[strallc:849124] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc62b042520]
[strallc:849124] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc5c5948120]
[strallc:849124] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc5c58c8c1a]
[strallc:849124] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc5c59683e3]
[strallc:849124] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc5c5664a13]
[strallc:849124] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc5c5720ce5]
[strallc:849124] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc5ecab52c3]
[strallc:849124] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc5ecabe7f9]
[strallc:849124] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc5eca5f628]
[strallc:849124] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc5eca62c2d]
[strallc:849124] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc5eca62ea9]
[strallc:849124] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc62b6cbd23]
[strallc:849124] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc62b749b0f]
[strallc:849124] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc62b7593e5]
[strallc:849124] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc6502dc35d]
[strallc:849124] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc6502dc585]
[strallc:849124] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55f99da5b0f6]
[strallc:849124] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc62c3c425b]
[strallc:849124] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc62c3ca223]
[strallc:849124] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc62c3cc133]
[strallc:849124] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc62c3cccf7]
[strallc:849124] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55f99da40adf]
[strallc:849124] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc62b029d90]
[strallc:849124] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc62b029e40]
[strallc:849124] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55f99da40ce5]
[strallc:849124] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 07 06:46 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.42e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000185 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000117 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000178 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000174 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000126 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000119 sec)
[strallc:849136] *** Process received signal ***
[strallc:849136] Signal: Floating point exception (8)
[strallc:849136] Signal code: Invalid floating point operation (7)
[strallc:849136] Failing at address: 0x7f6c5d948120
[strallc:849136] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6cbbc42520]
[strallc:849136] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6c5d948120]
[strallc:849136] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6c5d8c8c1a]
[strallc:849136] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6c5d9683e3]
[strallc:849136] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6c5d664a13]
[strallc:849136] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6c5d720ce5]
[strallc:849136] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6cab6b52c3]
[strallc:849136] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6cab6be7f9]
[strallc:849136] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6cab65f628]
[strallc:849136] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6cab662c2d]
[strallc:849136] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6cab662ea9]
[strallc:849136] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6cc1505d23]
[strallc:849136] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6cbcf49b0f]
[strallc:849136] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6cbcf593e5]
[strallc:849136] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6ce824435d]
[strallc:849136] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6ce8244585]
[strallc:849136] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x560c668f9e09]
[strallc:849136] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6cc15c425b]
[strallc:849136] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6cc15ca223]
[strallc:849136] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6cc15cc133]
[strallc:849136] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6cc15cccf7]
[strallc:849136] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x560c668eee1f]
[strallc:849136] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6cbbc29d90]
[strallc:849136] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6cbbc29e40]
[strallc:849136] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x560c668ef025]
[strallc:849136] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 07 06:46 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

[strallc:849148] *** Process received signal ***
[strallc:849148] Signal: Floating point exception (8)
[strallc:849148] Signal code: Invalid floating point operation (7)
[strallc:849148] Failing at address: 0x7fcec8348120
[strallc:849148] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcf26642520]
[strallc:849148] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcec8348120]
[strallc:849148] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcec82c8c1a]
[strallc:849148] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcec83683e3]
[strallc:849148] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcec8064a13]
[strallc:849148] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcec8120ce5]
[strallc:849148] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcf160b52c3]
[strallc:849148] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcf160be7f9]
[strallc:849148] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcf1605f628]
[strallc:849148] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcf16062c2d]
[strallc:849148] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcf16062ea9]
[strallc:849148] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcf2becbd23]
[strallc:849148] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcf2bf49b0f]
[strallc:849148] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcf2bf593e5]
[strallc:849148] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcf52e1935d]
[strallc:849148] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcf52e19585]
[strallc:849148] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x559a83607e95]
[strallc:849148] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcf31dc425b]
[strallc:849148] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcf31dca223]
[strallc:849148] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcf31dcc133]
[strallc:849148] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcf31dcccf7]
[strallc:849148] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x559a835fdfef]
[strallc:849148] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcf26629d90]
[strallc:849148] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcf26629e40]
[strallc:849148] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x559a835fe1f5]
[strallc:849148] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 07 06:46 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 07 06:46 MST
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
             time for copying A into supernodes:                0.000087 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000142 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000059 s
             total time spent:                                  0.000072 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000037 s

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
[Passed] (0.691 sec)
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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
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
[Passed] (0.0254 sec)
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
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000043 s
             time for numeric factorization:                    0.000101 s
             total time spent:                                  0.000143 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000043 s
             time for numeric factorization:                    0.000097 s
             total time spent:                                  0.000140 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000055 s
             total time spent:                                  0.000074 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000099 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000044 s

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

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
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000106 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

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
[Passed] (0.246 sec)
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
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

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
[Passed] (0.0344 sec)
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
             time for numeric factorization:                    0.000019 s
             total time spent:                                  0.000033 s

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
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000046 s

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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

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
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000051 s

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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000072 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000065 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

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
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000053 s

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
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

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
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000111 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000109 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000092 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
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
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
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
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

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
[Passed] (0.252 sec)

Total Time: 1.27 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.48 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 07 06:46 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.08e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000153 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.53e-05 sec)
[strallc:849172] *** Process received signal ***
[strallc:849172] Signal: Floating point exception (8)
[strallc:849172] Signal code: Invalid floating point operation (7)
[strallc:849172] Failing at address: 0x7f73c2548120
[strallc:849172] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f742a442520]
[strallc:849172] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f73c2548120]
[strallc:849172] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f73c24c8c1a]
[strallc:849172] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f73c25683e3]
[strallc:849172] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f73c2264a13]
[strallc:849172] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f73c2320ce5]
[strallc:849172] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f74140b52c3]
[strallc:849172] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f74140be7f9]
[strallc:849172] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f741405f628]
[strallc:849172] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7414062c2d]
[strallc:849172] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7414062ea9]
[strallc:849172] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f742ab96d23]
[strallc:849172] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f742af90b0f]
[strallc:849172] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f742afa03e5]
[strallc:849172] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f744cb2735d]
[strallc:849172] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f744cb27585]
[strallc:849172] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55bad5cdfe0b]
[strallc:849172] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f744caca25b]
[strallc:849172] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f744cad0223]
[strallc:849172] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f744cad2133]
[strallc:849172] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f744cad2cf7]
[strallc:849172] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55bad5cc92cf]
[strallc:849172] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f742a429d90]
[strallc:849172] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f742a429e40]
[strallc:849172] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55bad5cc94d5]
[strallc:849172] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 07 06:46 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.01e-06)

Running unit tests ...

[strallc:849184] *** Process received signal ***
[strallc:849184] Signal: Floating point exception (8)
[strallc:849184] Signal code: Invalid floating point operation (7)
[strallc:849184] Failing at address: 0x7f342d148120
[strallc:849184] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3495042520]
[strallc:849184] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f342d148120]
[strallc:849184] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f342d0c8c1a]
[strallc:849184] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f342d1683e3]
[strallc:849184] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f342ce64a13]
[strallc:849184] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f342cf20ce5]
[strallc:849184] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f347ecb52c3]
[strallc:849184] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f347ecbe7f9]
[strallc:849184] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f347ec5f628]
[strallc:849184] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f347ec62c2d]
[strallc:849184] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f347ec62ea9]
[strallc:849184] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f34966bbd23]
[strallc:849184] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3495b90b0f]
[strallc:849184] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3495ba03e5]
[strallc:849184] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f34b775c35d]
[strallc:849184] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f34b775c585]
[strallc:849184] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x560fd2e64d01]
[strallc:849184] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f34967c425b]
[strallc:849184] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f34967ca223]
[strallc:849184] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f34967cc133]
[strallc:849184] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f34967cccf7]
[strallc:849184] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x560fd2e4197f]
[strallc:849184] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3495029d90]
[strallc:849184] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3495029e40]
[strallc:849184] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x560fd2e41b85]
[strallc:849184] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 07 06:46 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:849196] *** Process received signal ***
[strallc:849196] Signal: Floating point exception (8)
[strallc:849196] Signal code: Invalid floating point operation (7)
[strallc:849196] Failing at address: 0x7fbb82748120
[strallc:849196] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbbe0a42520]
[strallc:849196] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbb82748120]
[strallc:849196] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbb826c8c1a]
[strallc:849196] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbb827683e3]
[strallc:849196] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbb82464a13]
[strallc:849196] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbb82520ce5]
[strallc:849196] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbbd04b52c3]
[strallc:849196] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbbd04be7f9]
[strallc:849196] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbbd045f628]
[strallc:849196] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbbd0462c2d]
[strallc:849196] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbbd0462ea9]
[strallc:849196] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbbe6305d23]
[strallc:849196] [12] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbbe1d49b0f]
[strallc:849196] [13] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbbe1d593e5]
[strallc:849196] [14] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbc0d04b35d]
[strallc:849196] [15] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbc0d04b585]
[strallc:849196] [16] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55ef1d425ad3]
[strallc:849196] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbbe63c425b]
[strallc:849196] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbbe63ca223]
[strallc:849196] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbbe63cc133]
[strallc:849196] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbbe63cccf7]
[strallc:849196] [21] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55ef1d4141ff]
[strallc:849196] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbbe0a29d90]
[strallc:849196] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbbe0a29e40]
[strallc:849196] [24] /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55ef1d414405]
[strallc:849196] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 07 06:46 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runTachoSolverUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.31e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.4997e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 6.814e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000073 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000127 s

ExternalInterface:: factorize time 0.000151021
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000054 s
             total time spent:                                  0.000067 s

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
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000037 s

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

tacho:: solve time (10) = 0.000402633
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

tacho:: solve time (10) = 0.000338151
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

ExternalInterface:: analyze time 4.9585e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.582e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

ExternalInterface:: factorize time 6.3022e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000044 s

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
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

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

tacho:: solve time (10) = 0.000380608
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
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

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

tacho:: solve time (10) = 0.000357144
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00236 sec)

Total Time: 0.00246 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 07 06:46 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests
"runMeshMapUnitTests" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.42e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0121 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00751 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00461 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00221 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00666 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000148 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.94e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00616 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00615 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00572 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00293 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00675 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00636 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00352 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00672 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.215 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.19 sec)

Total Time: 8.52 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.64 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 07 06:46 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-j4oq3w7/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 07 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.5e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000114 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.6e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.7e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000631 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 07 06:46 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 07 06:46 MST
