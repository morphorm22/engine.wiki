Start testing: Dec 13 07:05 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.29e-06)

Running unit tests ...

[strallc:517895] *** Process received signal ***
[strallc:517895] Signal: Floating point exception (8)
[strallc:517895] Signal code: Invalid floating point operation (7)
[strallc:517895] Failing at address: 0x7f1d4db48120
[strallc:517895] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1db5a42520]
[strallc:517895] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1d4db48120]
[strallc:517895] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1d4dac8c1a]
[strallc:517895] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1d4db683e3]
[strallc:517895] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1d4d864a13]
[strallc:517895] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1d4d920ce5]
[strallc:517895] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1d9f6b52c3]
[strallc:517895] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1d9f6be7f9]
[strallc:517895] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1d9f65f628]
[strallc:517895] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1d9f662c2d]
[strallc:517895] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1d9f662ea9]
[strallc:517895] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1db60cbd23]
[strallc:517895] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1db6149b0f]
[strallc:517895] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1db61593e5]
[strallc:517895] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1dd80ab35d]
[strallc:517895] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1dd80ab585]
[strallc:517895] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests64_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_0265fbce_50988118createSquareMatrixEv+0xfa)[0x55c956c2394a]
[strallc:517895] [17] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55c956c251bd]
[strallc:517895] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1db6dc425b]
[strallc:517895] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1db6dca223]
[strallc:517895] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1db6dcc133]
[strallc:517895] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1db6dcccf7]
[strallc:517895] [22] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55c956bef35f]
[strallc:517895] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1db5a29d90]
[strallc:517895] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1db5a29e40]
[strallc:517895] [25] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55c956bef565]
[strallc:517895] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 13 07:05 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runBLASUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.91e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000191 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.48e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.657 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.57e-05 sec)
[strallc:517907] *** Process received signal ***
[strallc:517907] Signal: Floating point exception (8)
[strallc:517907] Signal code: Invalid floating point operation (7)
[strallc:517907] Failing at address: 0x7f257ff48120
[strallc:517907] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f25ffc42520]
[strallc:517907] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f257ff48120]
[strallc:517907] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f257fec8c1a]
[strallc:517907] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f257ff683e3]
[strallc:517907] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f257fc64a13]
[strallc:517907] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f257fd20ce5]
[strallc:517907] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f25a92b52c3]
[strallc:517907] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f25a92be7f9]
[strallc:517907] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f25a925f628]
[strallc:517907] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f25a9262c2d]
[strallc:517907] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f25a9262ea9]
[strallc:517907] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2600292d23]
[strallc:517907] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2604b49b0f]
[strallc:517907] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2604b593e5]
[strallc:517907] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f260ade635d]
[strallc:517907] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f260ade6585]
[strallc:517907] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55992634fda8]
[strallc:517907] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f260ad8925b]
[strallc:517907] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f260ad8f223]
[strallc:517907] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f260ad91133]
[strallc:517907] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f260ad91cf7]
[strallc:517907] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests(main+0x4f)[0x55992634e08f]
[strallc:517907] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f25ffc29d90]
[strallc:517907] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f25ffc29e40]
[strallc:517907] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests(_start+0x25)[0x55992634e295]
[strallc:517907] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 13 07:05 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElectroThermalUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.83e-06)

Running unit tests ...

[strallc:517919] *** Process received signal ***
[strallc:517919] Signal: Floating point exception (8)
[strallc:517919] Signal code: Invalid floating point operation (7)
[strallc:517919] Failing at address: 0x7fcda1b48120
[strallc:517919] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fce09a42520]
[strallc:517919] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcda1b48120]
[strallc:517919] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcda1ac8c1a]
[strallc:517919] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcda1b683e3]
[strallc:517919] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcda1864a13]
[strallc:517919] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcda1920ce5]
[strallc:517919] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcdf36b52c3]
[strallc:517919] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcdf36be7f9]
[strallc:517919] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcdf365f628]
[strallc:517919] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcdf3662c2d]
[strallc:517919] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcdf3662ea9]
[strallc:517919] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fce0a196d23]
[strallc:517919] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fce0a590b0f]
[strallc:517919] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fce0a5a03e5]
[strallc:517919] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fce2c13635d]
[strallc:517919] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fce2c136585]
[strallc:517919] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5586106300a2]
[strallc:517919] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fce2c0d925b]
[strallc:517919] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fce2c0df223]
[strallc:517919] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fce2c0e1133]
[strallc:517919] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fce2c0e1cf7]
[strallc:517919] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5586106282ef]
[strallc:517919] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fce09a29d90]
[strallc:517919] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fce09a29e40]
[strallc:517919] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5586106284f5]
[strallc:517919] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 13 07:05 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.29e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000301 sec)
[strallc:517931] *** Process received signal ***
[strallc:517931] Signal: Floating point exception (8)
[strallc:517931] Signal code: Invalid floating point operation (7)
[strallc:517931] Failing at address: 0x7f1f7c148120
[strallc:517931] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1fe4042520]
[strallc:517931] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1f7c148120]
[strallc:517931] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f7c0c8c1a]
[strallc:517931] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f7c1683e3]
[strallc:517931] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f7be64a13]
[strallc:517931] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f7bf20ce5]
[strallc:517931] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1fcdcb52c3]
[strallc:517931] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1fcdcbe7f9]
[strallc:517931] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1fcdc5f628]
[strallc:517931] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1fcdc62c2d]
[strallc:517931] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1fcdc62ea9]
[strallc:517931] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1fe46cbd23]
[strallc:517931] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1fe4749b0f]
[strallc:517931] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1fe47593e5]
[strallc:517931] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f200668d35d]
[strallc:517931] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f200668d585]
[strallc:517931] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5601804d2408]
[strallc:517931] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1fe53c425b]
[strallc:517931] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1fe53ca223]
[strallc:517931] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1fe53cc133]
[strallc:517931] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1fe53cccf7]
[strallc:517931] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5601804c98ff]
[strallc:517931] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1fe4029d90]
[strallc:517931] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1fe4029e40]
[strallc:517931] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5601804c9b05]
[strallc:517931] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 13 07:05 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.43e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000165 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000108 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.79e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.69e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.34e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.23e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.23e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.29e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.64e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.2e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.05e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000107 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.06e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.87e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.87e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.85e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.58e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.88e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.55e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.5e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.45e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.4e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.39e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.4e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.4e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.44e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.4e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.43e-05 sec)

Total Time: 0.00151 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 13 07:05 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00037 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.81e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000245 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00108 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000976 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000115 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000438 sec)

Total Time: 0.00362 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 13 07:05 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runMaterialBasisUnitTests" start time: Dec 13 07:05 MST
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

[Passed] (0.000233 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.55e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000136 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000116 sec)

Total Time: 0.000646 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 13 07:05 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runReadDataUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.94e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.91e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.24e-05 sec)
[strallc:517979] *** Process received signal ***
[strallc:517979] Signal: Floating point exception (8)
[strallc:517979] Signal code: Invalid floating point operation (7)
[strallc:517979] Failing at address: 0x7f955d748120
[strallc:517979] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f95c5642520]
[strallc:517979] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f955d748120]
[strallc:517979] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f955d6c8c1a]
[strallc:517979] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f955d7683e3]
[strallc:517979] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f955d464a13]
[strallc:517979] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f955d520ce5]
[strallc:517979] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95af2b52c3]
[strallc:517979] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95af2be7f9]
[strallc:517979] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f95af25f628]
[strallc:517979] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f95af262c2d]
[strallc:517979] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f95af262ea9]
[strallc:517979] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f95e7c41d23]
[strallc:517979] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f95c6949b0f]
[strallc:517979] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f95c69593e5]
[strallc:517979] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f95e7da935d]
[strallc:517979] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f95e7da9585]
[strallc:517979] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56061c7453c7]
[strallc:517979] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95e7d4c25b]
[strallc:517979] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f95e7d52223]
[strallc:517979] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f95e7d54133]
[strallc:517979] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f95e7d54cf7]
[strallc:517979] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests(main+0x4f)[0x56061c73feef]
[strallc:517979] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f95c5629d90]
[strallc:517979] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f95c5629e40]
[strallc:517979] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests(_start+0x25)[0x56061c7400f5]
[strallc:517979] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 13 07:05 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.23e-06)

Running unit tests ...

[strallc:517991] *** Process received signal ***
[strallc:517991] Signal: Floating point exception (8)
[strallc:517991] Signal code: Invalid floating point operation (7)
[strallc:517991] Failing at address: 0x7fb7fdb48120
[strallc:517991] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb865a42520]
[strallc:517991] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb7fdb48120]
[strallc:517991] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb7fdac8c1a]
[strallc:517991] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb7fdb683e3]
[strallc:517991] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb7fd864a13]
[strallc:517991] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb7fd920ce5]
[strallc:517991] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb84f6b52c3]
[strallc:517991] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb84f6be7f9]
[strallc:517991] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb84f65f628]
[strallc:517991] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb84f662c2d]
[strallc:517991] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb84f662ea9]
[strallc:517991] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb8660cbd23]
[strallc:517991] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb866149b0f]
[strallc:517991] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb8661593e5]
[strallc:517991] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb88806635d]
[strallc:517991] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb888066585]
[strallc:517991] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55d61c219e74]
[strallc:517991] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb866dc425b]
[strallc:517991] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb866dca223]
[strallc:517991] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb866dcc133]
[strallc:517991] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb866dcccf7]
[strallc:517991] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55d61c215eef]
[strallc:517991] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb865a29d90]
[strallc:517991] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb865a29e40]
[strallc:517991] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55d61c2160f5]
[strallc:517991] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 13 07:05 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElementUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.63e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (6.8e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (4.96e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000103 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.36e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.78e-05 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.95e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.98e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.99e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.91e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.1e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.14e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.12e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.95e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000175 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.22e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.66e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.57e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.53e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.66e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000134 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.59e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.66e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.3e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.93e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (5.46e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.38e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.61e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.92e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.8e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.9e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.36e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.12e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.13e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.55e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.12e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.08e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.14e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.03e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.44e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.12e-05 sec)
[strallc:518003] *** Process received signal ***
[strallc:518003] Signal: Floating point exception (8)
[strallc:518003] Signal code: Invalid floating point operation (7)
[strallc:518003] Failing at address: 0x7fb5e5348120
[strallc:518003] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb66e842520]
[strallc:518003] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb5e5348120]
[strallc:518003] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb5e52c8c1a]
[strallc:518003] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb5e53683e3]
[strallc:518003] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb5e5064a13]
[strallc:518003] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb5e5120ce5]
[strallc:518003] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb636eb52c3]
[strallc:518003] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb636ebe7f9]
[strallc:518003] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb636e5f628]
[strallc:518003] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb636e62c2d]
[strallc:518003] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb636e62ea9]
[strallc:518003] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb66ea92d23]
[strallc:518003] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb66f376b0f]
[strallc:518003] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb66f3863e5]
[strallc:518003] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb66fbd835d]
[strallc:518003] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb66fbd8585]
[strallc:518003] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55ec1e7f0cb1]
[strallc:518003] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb66fb7b25b]
[strallc:518003] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb66fb81223]
[strallc:518003] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb66fb83133]
[strallc:518003] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb66fb83cf7]
[strallc:518003] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests(main+0x4f)[0x55ec1e7b598f]
[strallc:518003] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb66e829d90]
[strallc:518003] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb66e829e40]
[strallc:518003] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests(_start+0x25)[0x55ec1e7b5b95]
[strallc:518003] *** End of error message ***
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
"runElementUnitTests" end time: Dec 13 07:05 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000265 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.69e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.85e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.68e-06 sec)

Total Time: 0.000416 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 13 07:05 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runTensorNormUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.74e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000326 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000168 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000157 sec)

Total Time: 0.000743 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 13 07:05 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.78e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.61e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.42e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.41e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.17e-05 sec)

Total Time: 0.00029 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 13 07:05 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runThermostaticUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000165 sec)
[strallc:518051] *** Process received signal ***
[strallc:518051] Signal: Floating point exception (8)
[strallc:518051] Signal code: Invalid floating point operation (7)
[strallc:518051] Failing at address: 0x7fcac8348120
[strallc:518051] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcb30242520]
[strallc:518051] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcac8348120]
[strallc:518051] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcac82c8c1a]
[strallc:518051] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcac83683e3]
[strallc:518051] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcac8064a13]
[strallc:518051] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcac8120ce5]
[strallc:518051] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcb19eb52c3]
[strallc:518051] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcb19ebe7f9]
[strallc:518051] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcb19e5f628]
[strallc:518051] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcb19e62c2d]
[strallc:518051] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcb19e62ea9]
[strallc:518051] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcb30996d23]
[strallc:518051] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcb30d90b0f]
[strallc:518051] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcb30da03e5]
[strallc:518051] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcb5291235d]
[strallc:518051] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcb52912585]
[strallc:518051] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e53b6ab4f8]
[strallc:518051] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcb528b525b]
[strallc:518051] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcb528bb223]
[strallc:518051] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcb528bd133]
[strallc:518051] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcb528bdcf7]
[strallc:518051] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55e53b69996f]
[strallc:518051] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcb30229d90]
[strallc:518051] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcb30229e40]
[strallc:518051] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55e53b699b75]
[strallc:518051] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 13 07:05 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElastostaticUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

[strallc:518063] *** Process received signal ***
[strallc:518063] Signal: Floating point exception (8)
[strallc:518063] Signal code: Invalid floating point operation (7)
[strallc:518063] Failing at address: 0x7f1796348120
[strallc:518063] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f17fe242520]
[strallc:518063] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1796348120]
[strallc:518063] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f17962c8c1a]
[strallc:518063] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f17963683e3]
[strallc:518063] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1796064a13]
[strallc:518063] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1796120ce5]
[strallc:518063] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f17e7eb52c3]
[strallc:518063] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f17e7ebe7f9]
[strallc:518063] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f17e7e5f628]
[strallc:518063] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f17e7e62c2d]
[strallc:518063] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f17e7e62ea9]
[strallc:518063] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f17fe996d23]
[strallc:518063] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f17fed90b0f]
[strallc:518063] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f17feda03e5]
[strallc:518063] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f182094c35d]
[strallc:518063] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f182094c585]
[strallc:518063] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564fa386f1f3]
[strallc:518063] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f18208ef25b]
[strallc:518063] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f18208f5223]
[strallc:518063] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f18208f7133]
[strallc:518063] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f18208f7cf7]
[strallc:518063] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests(main+0x4f)[0x564fa385d13f]
[strallc:518063] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f17fe229d90]
[strallc:518063] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f17fe229e40]
[strallc:518063] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests(_start+0x25)[0x564fa385d345]
[strallc:518063] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 13 07:05 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

[strallc:518075] *** Process received signal ***
[strallc:518075] Signal: Floating point exception (8)
[strallc:518075] Signal code: Invalid floating point operation (7)
[strallc:518075] Failing at address: 0x7f47c2d48120
[strallc:518075] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f482ac42520]
[strallc:518075] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f47c2d48120]
[strallc:518075] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f47c2cc8c1a]
[strallc:518075] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f47c2d683e3]
[strallc:518075] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f47c2a64a13]
[strallc:518075] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f47c2b20ce5]
[strallc:518075] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f48148b52c3]
[strallc:518075] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f48148be7f9]
[strallc:518075] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f481485f628]
[strallc:518075] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4814862c2d]
[strallc:518075] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4814862ea9]
[strallc:518075] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f482b2cbd23]
[strallc:518075] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f482b349b0f]
[strallc:518075] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f482b3593e5]
[strallc:518075] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f484d2a535d]
[strallc:518075] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f484d2a5585]
[strallc:518075] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5641ee87a863]
[strallc:518075] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f482bfc425b]
[strallc:518075] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f482bfca223]
[strallc:518075] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f482bfcc133]
[strallc:518075] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f482bfcccf7]
[strallc:518075] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5641ee866d5f]
[strallc:518075] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f482ac29d90]
[strallc:518075] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f482ac29e40]
[strallc:518075] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5641ee866f65]
[strallc:518075] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 13 07:05 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runThermoelasticUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.16e-06)

Running unit tests ...

[strallc:518087] *** Process received signal ***
[strallc:518087] Signal: Floating point exception (8)
[strallc:518087] Signal code: Invalid floating point operation (7)
[strallc:518087] Failing at address: 0x7f196ef48120
[strallc:518087] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f19d6e42520]
[strallc:518087] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f196ef48120]
[strallc:518087] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f196eec8c1a]
[strallc:518087] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f196ef683e3]
[strallc:518087] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f196ec64a13]
[strallc:518087] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f196ed20ce5]
[strallc:518087] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f19c0ab52c3]
[strallc:518087] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f19c0abe7f9]
[strallc:518087] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f19c0a5f628]
[strallc:518087] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f19c0a62c2d]
[strallc:518087] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f19c0a62ea9]
[strallc:518087] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f19d7596d23]
[strallc:518087] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f19d7990b0f]
[strallc:518087] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f19d79a03e5]
[strallc:518087] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f19f954a605]
[strallc:518087] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x555bac1679e4]
[strallc:518087] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f19f94f125b]
[strallc:518087] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f19f94f7223]
[strallc:518087] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f19f94f9133]
[strallc:518087] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f19f94f9cf7]
[strallc:518087] [20] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x555bac16337f]
[strallc:518087] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f19d6e29d90]
[strallc:518087] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f19d6e29e40]
[strallc:518087] [23] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x555bac163585]
[strallc:518087] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 13 07:05 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runAugLagStressUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000145 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.18e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.68e-05 sec)
[strallc:518099] *** Process received signal ***
[strallc:518099] Signal: Floating point exception (8)
[strallc:518099] Signal code: Invalid floating point operation (7)
[strallc:518099] Failing at address: 0x7ff06bf48120
[strallc:518099] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff0ca242520]
[strallc:518099] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff06bf48120]
[strallc:518099] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff06bec8c1a]
[strallc:518099] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff06bf683e3]
[strallc:518099] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff06bc64a13]
[strallc:518099] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff06bd20ce5]
[strallc:518099] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff0b9cb52c3]
[strallc:518099] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff0b9cbe7f9]
[strallc:518099] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff0b9c5f628]
[strallc:518099] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff0b9c62c2d]
[strallc:518099] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff0b9c62ea9]
[strallc:518099] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff0cfb05d23]
[strallc:518099] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff0cb549b0f]
[strallc:518099] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff0cb5593e5]
[strallc:518099] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff0f683035d]
[strallc:518099] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff0f6830585]
[strallc:518099] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x562996de580e]
[strallc:518099] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff0cfbc425b]
[strallc:518099] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff0cfbca223]
[strallc:518099] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff0cfbcc133]
[strallc:518099] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff0cfbcccf7]
[strallc:518099] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests(main+0x4f)[0x562996dd3a6f]
[strallc:518099] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff0ca229d90]
[strallc:518099] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff0ca229e40]
[strallc:518099] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests(_start+0x25)[0x562996dd3c75]
[strallc:518099] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 13 07:05 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElectrostaticsUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.02e-06)

Running unit tests ...

[strallc:518111] *** Process received signal ***
[strallc:518111] Signal: Floating point exception (8)
[strallc:518111] Signal code: Invalid floating point operation (7)
[strallc:518111] Failing at address: 0x7fdfad948120
[strallc:518111] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe015842520]
[strallc:518111] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdfad948120]
[strallc:518111] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdfad8c8c1a]
[strallc:518111] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdfad9683e3]
[strallc:518111] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdfad664a13]
[strallc:518111] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdfad720ce5]
[strallc:518111] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdfff4b52c3]
[strallc:518111] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdfff4be7f9]
[strallc:518111] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdfff45f628]
[strallc:518111] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdfff462c2d]
[strallc:518111] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdfff462ea9]
[strallc:518111] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe016f05d23]
[strallc:518111] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe016390b0f]
[strallc:518111] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe0163a03e5]
[strallc:518111] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe037fe335d]
[strallc:518111] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe037fe3585]
[strallc:518111] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56034a966b78]
[strallc:518111] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe016fc425b]
[strallc:518111] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe016fca223]
[strallc:518111] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe016fcc133]
[strallc:518111] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe016fcccf7]
[strallc:518111] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56034a960caf]
[strallc:518111] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe015829d90]
[strallc:518111] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe015829e40]
[strallc:518111] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56034a960eb5]
[strallc:518111] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 13 07:05 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElectroelasticUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.53e-06)

Running unit tests ...

[strallc:518123] *** Process received signal ***
[strallc:518123] Signal: Floating point exception (8)
[strallc:518123] Signal code: Invalid floating point operation (7)
[strallc:518123] Failing at address: 0x7f776a148120
[strallc:518123] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f77d2042520]
[strallc:518123] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f776a148120]
[strallc:518123] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f776a0c8c1a]
[strallc:518123] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f776a1683e3]
[strallc:518123] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7769e64a13]
[strallc:518123] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7769f20ce5]
[strallc:518123] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f77bbcb52c3]
[strallc:518123] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f77bbcbe7f9]
[strallc:518123] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f77bbc5f628]
[strallc:518123] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f77bbc62c2d]
[strallc:518123] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f77bbc62ea9]
[strallc:518123] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f77d36dad23]
[strallc:518123] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f77d2b90b0f]
[strallc:518123] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f77d2ba03e5]
[strallc:518123] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f77f477b35d]
[strallc:518123] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f77f477b585]
[strallc:518123] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55e17293c960]
[strallc:518123] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f77d37c425b]
[strallc:518123] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f77d37ca223]
[strallc:518123] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f77d37cc133]
[strallc:518123] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f77d37cccf7]
[strallc:518123] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55e1729398ff]
[strallc:518123] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f77d2029d90]
[strallc:518123] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f77d2029e40]
[strallc:518123] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55e172939b05]
[strallc:518123] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 13 07:05 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.73e-06)

Running unit tests ...

[strallc:518135] *** Process received signal ***
[strallc:518135] Signal: Floating point exception (8)
[strallc:518135] Signal code: Invalid floating point operation (7)
[strallc:518135] Failing at address: 0x7fdbd5948120
[strallc:518135] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdc3d842520]
[strallc:518135] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdbd5948120]
[strallc:518135] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdbd58c8c1a]
[strallc:518135] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdbd59683e3]
[strallc:518135] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdbd5664a13]
[strallc:518135] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdbd5720ce5]
[strallc:518135] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdc274b52c3]
[strallc:518135] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdc274be7f9]
[strallc:518135] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdc2745f628]
[strallc:518135] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdc27462c2d]
[strallc:518135] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdc27462ea9]
[strallc:518135] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdc3eee0d23]
[strallc:518135] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdc3e390b0f]
[strallc:518135] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdc3e3a03e5]
[strallc:518135] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fdc5ff7f605]
[strallc:518135] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x55e2f54f47c3]
[strallc:518135] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdc3efc425b]
[strallc:518135] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdc3efca223]
[strallc:518135] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdc3efcc133]
[strallc:518135] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdc3efcccf7]
[strallc:518135] [20] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55e2f54f14cf]
[strallc:518135] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdc3d829d90]
[strallc:518135] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdc3d829e40]
[strallc:518135] [23] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55e2f54f16d5]
[strallc:518135] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 13 07:05 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 13 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.02e-06)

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
             time for copying A into supernodes:                0.000077 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000122 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000062 s

TachoSolver: Release
====================
[Passed] (0.000988 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000308 sec)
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
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000014 s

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
[Passed] (0.000512 sec)
[strallc:518147] *** Process received signal ***
[strallc:518147] Signal: Floating point exception (8)
[strallc:518147] Signal code: Invalid floating point operation (7)
[strallc:518147] Failing at address: 0x7f3ef3948120
[strallc:518147] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3f59042520]
[strallc:518147] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3ef3948120]
[strallc:518147] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3ef38c8c1a]
[strallc:518147] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3ef39683e3]
[strallc:518147] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3ef3664a13]
[strallc:518147] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3ef3720ce5]
[strallc:518147] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3f1aab52c3]
[strallc:518147] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3f1aabe7f9]
[strallc:518147] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3f1aa5f628]
[strallc:518147] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3f1aa62c2d]
[strallc:518147] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3f1aa62ea9]
[strallc:518147] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3f59b4cd23]
[strallc:518147] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3f59662b0f]
[strallc:518147] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3f596723e5]
[strallc:518147] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3f7e29635d]
[strallc:518147] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3f7e296585]
[strallc:518147] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55568d3630f6]
[strallc:518147] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3f59dc425b]
[strallc:518147] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3f59dca223]
[strallc:518147] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3f59dcc133]
[strallc:518147] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3f59dcccf7]
[strallc:518147] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55568d348adf]
[strallc:518147] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3f59029d90]
[strallc:518147] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3f59029e40]
[strallc:518147] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55568d348ce5]
[strallc:518147] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 13 07:06 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000182 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000116 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00018 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000171 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000127 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000119 sec)
[strallc:518159] *** Process received signal ***
[strallc:518159] Signal: Floating point exception (8)
[strallc:518159] Signal code: Invalid floating point operation (7)
[strallc:518159] Failing at address: 0x7f47cbd48120
[strallc:518159] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f482a042520]
[strallc:518159] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f47cbd48120]
[strallc:518159] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f47cbcc8c1a]
[strallc:518159] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f47cbd683e3]
[strallc:518159] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f47cba64a13]
[strallc:518159] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f47cbb20ce5]
[strallc:518159] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4819ab52c3]
[strallc:518159] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4819abe7f9]
[strallc:518159] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4819a5f628]
[strallc:518159] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4819a62c2d]
[strallc:518159] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4819a62ea9]
[strallc:518159] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4835688d23]
[strallc:518159] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f482f949b0f]
[strallc:518159] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f482f9593e5]
[strallc:518159] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f485681135d]
[strallc:518159] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4856811585]
[strallc:518159] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55951dc25e09]
[strallc:518159] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f485668125b]
[strallc:518159] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4856687223]
[strallc:518159] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4856689133]
[strallc:518159] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4856689cf7]
[strallc:518159] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55951dc1ae1f]
[strallc:518159] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f482a029d90]
[strallc:518159] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f482a029e40]
[strallc:518159] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55951dc1b025]
[strallc:518159] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 13 07:06 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

Running unit tests ...

[strallc:518171] *** Process received signal ***
[strallc:518171] Signal: Floating point exception (8)
[strallc:518171] Signal code: Invalid floating point operation (7)
[strallc:518171] Failing at address: 0x7f3c3c748120
[strallc:518171] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3c9aa42520]
[strallc:518171] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3c3c748120]
[strallc:518171] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3c3c6c8c1a]
[strallc:518171] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3c3c7683e3]
[strallc:518171] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3c3c464a13]
[strallc:518171] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3c3c520ce5]
[strallc:518171] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3c8a4b52c3]
[strallc:518171] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3c8a4be7f9]
[strallc:518171] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3c8a45f628]
[strallc:518171] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3c8a462c2d]
[strallc:518171] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3c8a462ea9]
[strallc:518171] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3c9bd96d23]
[strallc:518171] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3c9ff49b0f]
[strallc:518171] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3c9ff593e5]
[strallc:518171] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3cc71a335d]
[strallc:518171] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3cc71a3585]
[strallc:518171] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x557455a21e95]
[strallc:518171] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3ca613125b]
[strallc:518171] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3ca6137223]
[strallc:518171] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3ca6139133]
[strallc:518171] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3ca6139cf7]
[strallc:518171] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x557455a17fef]
[strallc:518171] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3c9aa29d90]
[strallc:518171] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3c9aa29e40]
[strallc:518171] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x557455a181f5]
[strallc:518171] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 13 07:06 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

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
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000140 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000029 s
             time for numeric solve:                            0.000060 s
             total time spent:                                  0.000089 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.696 sec)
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
             total time spent:                                  0.000017 s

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
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.0261 sec)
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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000051 s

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000058 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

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
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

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
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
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
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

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
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000065 s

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
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000040 s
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
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000025 s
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
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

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
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000097 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000028 s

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
[Passed] (0.0335 sec)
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
             total time spent:                                  0.000029 s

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
[Passed] (0.0257 sec)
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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000056 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000057 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000050 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000080 s
             total time spent:                                  0.000119 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000034 s
             total time spent:                                  0.000056 s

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
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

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
[Passed] (0.248 sec)

Total Time: 1.28 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.48 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 13 07:06 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.1e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000155 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.44e-05 sec)
[strallc:518195] *** Process received signal ***
[strallc:518195] Signal: Floating point exception (8)
[strallc:518195] Signal code: Invalid floating point operation (7)
[strallc:518195] Failing at address: 0x7f3452748120
[strallc:518195] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f34ba642520]
[strallc:518195] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3452748120]
[strallc:518195] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f34526c8c1a]
[strallc:518195] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f34527683e3]
[strallc:518195] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3452464a13]
[strallc:518195] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3452520ce5]
[strallc:518195] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f34a42b52c3]
[strallc:518195] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f34a42be7f9]
[strallc:518195] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f34a425f628]
[strallc:518195] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f34a4262c2d]
[strallc:518195] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f34a4262ea9]
[strallc:518195] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f34bbce5d23]
[strallc:518195] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f34bb190b0f]
[strallc:518195] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f34bb1a03e5]
[strallc:518195] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f34dcd8835d]
[strallc:518195] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f34dcd88585]
[strallc:518195] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x556b808cbe0b]
[strallc:518195] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f34bbdc425b]
[strallc:518195] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f34bbdca223]
[strallc:518195] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f34bbdcc133]
[strallc:518195] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f34bbdcccf7]
[strallc:518195] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x556b808b52cf]
[strallc:518195] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f34ba629d90]
[strallc:518195] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f34ba629e40]
[strallc:518195] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x556b808b54d5]
[strallc:518195] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 13 07:06 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

[strallc:518207] *** Process received signal ***
[strallc:518207] Signal: Floating point exception (8)
[strallc:518207] Signal code: Invalid floating point operation (7)
[strallc:518207] Failing at address: 0x7f5689748120
[strallc:518207] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f56f1642520]
[strallc:518207] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5689748120]
[strallc:518207] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f56896c8c1a]
[strallc:518207] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f56897683e3]
[strallc:518207] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5689464a13]
[strallc:518207] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5689520ce5]
[strallc:518207] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f56db2b52c3]
[strallc:518207] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f56db2be7f9]
[strallc:518207] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f56db25f628]
[strallc:518207] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f56db262c2d]
[strallc:518207] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f56db262ea9]
[strallc:518207] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f56f2cdad23]
[strallc:518207] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f56f2190b0f]
[strallc:518207] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f56f21a03e5]
[strallc:518207] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5713d7c35d]
[strallc:518207] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5713d7c585]
[strallc:518207] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55695d6e1d01]
[strallc:518207] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f56f2dc425b]
[strallc:518207] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f56f2dca223]
[strallc:518207] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f56f2dcc133]
[strallc:518207] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f56f2dcccf7]
[strallc:518207] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55695d6be97f]
[strallc:518207] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f56f1629d90]
[strallc:518207] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f56f1629e40]
[strallc:518207] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55695d6beb85]
[strallc:518207] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 13 07:06 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

[strallc:518219] *** Process received signal ***
[strallc:518219] Signal: Floating point exception (8)
[strallc:518219] Signal code: Invalid floating point operation (7)
[strallc:518219] Failing at address: 0x7fbc69b48120
[strallc:518219] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbcc7e42520]
[strallc:518219] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbc69b48120]
[strallc:518219] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbc69ac8c1a]
[strallc:518219] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbc69b683e3]
[strallc:518219] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbc69864a13]
[strallc:518219] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbc69920ce5]
[strallc:518219] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbcb78b52c3]
[strallc:518219] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbcb78be7f9]
[strallc:518219] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbcb785f628]
[strallc:518219] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbcb7862c2d]
[strallc:518219] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbcb7862ea9]
[strallc:518219] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbccd6cbd23]
[strallc:518219] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbccd749b0f]
[strallc:518219] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbccd7593e5]
[strallc:518219] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbcf45dd35d]
[strallc:518219] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbcf45dd585]
[strallc:518219] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55aa032dcad3]
[strallc:518219] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbcd35c425b]
[strallc:518219] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbcd35ca223]
[strallc:518219] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbcd35cc133]
[strallc:518219] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbcd35cccf7]
[strallc:518219] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55aa032cb1ff]
[strallc:518219] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbcc7e29d90]
[strallc:518219] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbcc7e29e40]
[strallc:518219] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55aa032cb405]
[strallc:518219] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 13 07:06 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runTachoSolverUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.27e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.4787e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.1971e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000087 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000140 s

ExternalInterface:: factorize time 0.000164417
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000055 s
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
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

tacho:: solve time (10) = 0.000389335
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
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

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

tacho:: solve time (10) = 0.000331295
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

ExternalInterface:: analyze time 4.8469e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.183e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000047 s

ExternalInterface:: factorize time 6.0349e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000043 s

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

tacho:: solve time (10) = 0.000377811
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

tacho:: solve time (10) = 0.000347532
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00233 sec)

Total Time: 0.00242 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 13 07:06 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runMeshMapUnitTests" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.97e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0117 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00755 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00462 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00224 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00658 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000188 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.000101 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00618 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00616 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.0057 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00297 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00676 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00635 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.0035 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00673 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.212 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.07 sec)

Total Time: 8.4 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.53 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 13 07:06 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 13 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (1e-05 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000112 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000611 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 13 07:06 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 13 07:06 MST
