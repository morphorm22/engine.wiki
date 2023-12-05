Start testing: Dec 05 06:46 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.17e-06)

Running unit tests ...

[strallc:1569934] *** Process received signal ***
[strallc:1569934] Signal: Floating point exception (8)
[strallc:1569934] Signal code: Invalid floating point operation (7)
[strallc:1569934] Failing at address: 0x7f15c9d48120
[strallc:1569934] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1631c42520]
[strallc:1569934] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f15c9d48120]
[strallc:1569934] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f15c9cc8c1a]
[strallc:1569934] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f15c9d683e3]
[strallc:1569934] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f15c9a64a13]
[strallc:1569934] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f15c9b20ce5]
[strallc:1569934] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f15f18b52c3]
[strallc:1569934] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f15f18be7f9]
[strallc:1569934] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f15f185f628]
[strallc:1569934] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f15f1862c2d]
[strallc:1569934] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f15f1862ea9]
[strallc:1569934] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f16322cbd23]
[strallc:1569934] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1632349b0f]
[strallc:1569934] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f16323593e5]
[strallc:1569934] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f165432135d]
[strallc:1569934] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1654321585]
[strallc:1569934] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_e1cf01a4_156185018createSquareMatrixEv+0xfa)[0x55903b38c94a]
[strallc:1569934] [17] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55903b38e1bd]
[strallc:1569934] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1632fc425b]
[strallc:1569934] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1632fca223]
[strallc:1569934] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1632fcc133]
[strallc:1569934] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1632fcccf7]
[strallc:1569934] [22] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55903b35835f]
[strallc:1569934] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1631c29d90]
[strallc:1569934] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1631c29e40]
[strallc:1569934] [25] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55903b358565]
[strallc:1569934] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 05 06:46 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runBLASUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000175 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.24e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.664 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.11e-05 sec)
[strallc:1569946] *** Process received signal ***
[strallc:1569946] Signal: Floating point exception (8)
[strallc:1569946] Signal code: Invalid floating point operation (7)
[strallc:1569946] Failing at address: 0x7f61c9948120
[strallc:1569946] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6249642520]
[strallc:1569946] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f61c9948120]
[strallc:1569946] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f61c98c8c1a]
[strallc:1569946] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f61c99683e3]
[strallc:1569946] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f61c9664a13]
[strallc:1569946] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f61c9720ce5]
[strallc:1569946] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f61cc0b52c3]
[strallc:1569946] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f61cc0be7f9]
[strallc:1569946] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f61cc05f628]
[strallc:1569946] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f61cc062c2d]
[strallc:1569946] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f61cc062ea9]
[strallc:1569946] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6249c92d23]
[strallc:1569946] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f624e549b0f]
[strallc:1569946] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f624e5593e5]
[strallc:1569946] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f625479435d]
[strallc:1569946] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6254794585]
[strallc:1569946] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56459171ada8]
[strallc:1569946] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f625473725b]
[strallc:1569946] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f625473d223]
[strallc:1569946] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f625473f133]
[strallc:1569946] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f625473fcf7]
[strallc:1569946] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BLASUnitTests(main+0x4f)[0x56459171908f]
[strallc:1569946] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6249629d90]
[strallc:1569946] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6249629e40]
[strallc:1569946] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BLASUnitTests(_start+0x25)[0x564591719295]
[strallc:1569946] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 05 06:46 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElectroThermalUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-06)

Running unit tests ...

[strallc:1569958] *** Process received signal ***
[strallc:1569958] Signal: Floating point exception (8)
[strallc:1569958] Signal code: Invalid floating point operation (7)
[strallc:1569958] Failing at address: 0x7fbe91948120
[strallc:1569958] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbef9842520]
[strallc:1569958] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbe91948120]
[strallc:1569958] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe918c8c1a]
[strallc:1569958] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe919683e3]
[strallc:1569958] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe91664a13]
[strallc:1569958] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe91720ce5]
[strallc:1569958] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbee34b52c3]
[strallc:1569958] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbee34be7f9]
[strallc:1569958] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbee345f628]
[strallc:1569958] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbee3462c2d]
[strallc:1569958] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbee3462ea9]
[strallc:1569958] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbef9f96d23]
[strallc:1569958] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbefa390b0f]
[strallc:1569958] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbefa3a03e5]
[strallc:1569958] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbf1bfe135d]
[strallc:1569958] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbf1bfe1585]
[strallc:1569958] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x560f4a73c0a2]
[strallc:1569958] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbf1bf8425b]
[strallc:1569958] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbf1bf8a223]
[strallc:1569958] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbf1bf8c133]
[strallc:1569958] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbf1bf8ccf7]
[strallc:1569958] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x560f4a7342ef]
[strallc:1569958] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbef9829d90]
[strallc:1569958] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbef9829e40]
[strallc:1569958] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x560f4a7344f5]
[strallc:1569958] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 05 06:46 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.43e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000319 sec)
[strallc:1569970] *** Process received signal ***
[strallc:1569970] Signal: Floating point exception (8)
[strallc:1569970] Signal code: Invalid floating point operation (7)
[strallc:1569970] Failing at address: 0x7f1d17548120
[strallc:1569970] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1d7f442520]
[strallc:1569970] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1d17548120]
[strallc:1569970] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1d174c8c1a]
[strallc:1569970] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1d175683e3]
[strallc:1569970] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1d17264a13]
[strallc:1569970] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1d17320ce5]
[strallc:1569970] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1d690b52c3]
[strallc:1569970] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1d690be7f9]
[strallc:1569970] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1d6905f628]
[strallc:1569970] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1d69062c2d]
[strallc:1569970] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1d69062ea9]
[strallc:1569970] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1d7facbd23]
[strallc:1569970] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1d7fb49b0f]
[strallc:1569970] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1d7fb593e5]
[strallc:1569970] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1da1b5135d]
[strallc:1569970] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1da1b51585]
[strallc:1569970] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55799b76c408]
[strallc:1569970] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1d807c425b]
[strallc:1569970] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1d807ca223]
[strallc:1569970] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1d807cc133]
[strallc:1569970] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1d807cccf7]
[strallc:1569970] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55799b7638ff]
[strallc:1569970] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1d7f429d90]
[strallc:1569970] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1d7f429e40]
[strallc:1569970] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55799b763b05]
[strallc:1569970] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 05 06:46 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.15e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00015 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000111 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.87e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.78e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.48e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.66e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.35e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.3e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.24e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.07e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.00011 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.11e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.83e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.64e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.82e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.82e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.53e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.48e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.37e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.27e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)

Total Time: 0.00151 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 05 06:46 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.07e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000366 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.55e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000246 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000981 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000157 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00101 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000118 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000445 sec)

Total Time: 0.00355 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 05 06:46 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runMaterialBasisUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.78e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000224 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.39e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000133 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000114 sec)

Total Time: 0.000607 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 05 06:46 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runReadDataUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.37e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.32e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.49e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.65e-05 sec)
[strallc:1570018] *** Process received signal ***
[strallc:1570018] Signal: Floating point exception (8)
[strallc:1570018] Signal code: Invalid floating point operation (7)
[strallc:1570018] Failing at address: 0x7f9714348120
[strallc:1570018] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f977c242520]
[strallc:1570018] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9714348120]
[strallc:1570018] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f97142c8c1a]
[strallc:1570018] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f97143683e3]
[strallc:1570018] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9714064a13]
[strallc:1570018] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9714120ce5]
[strallc:1570018] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9765eb52c3]
[strallc:1570018] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9765ebe7f9]
[strallc:1570018] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9765e5f628]
[strallc:1570018] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9765e62c2d]
[strallc:1570018] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9765e62ea9]
[strallc:1570018] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f977cdddd23]
[strallc:1570018] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f977d549b0f]
[strallc:1570018] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f977d5593e5]
[strallc:1570018] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f979e9d335d]
[strallc:1570018] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f979e9d3585]
[strallc:1570018] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x560858e1b3c7]
[strallc:1570018] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f979e97625b]
[strallc:1570018] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f979e97c223]
[strallc:1570018] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f979e97e133]
[strallc:1570018] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f979e97ecf7]
[strallc:1570018] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ReadDataUnitTests(main+0x4f)[0x560858e15eef]
[strallc:1570018] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f977c229d90]
[strallc:1570018] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f977c229e40]
[strallc:1570018] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ReadDataUnitTests(_start+0x25)[0x560858e160f5]
[strallc:1570018] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 05 06:46 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 05 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

[strallc:1570031] *** Process received signal ***
[strallc:1570031] Signal: Floating point exception (8)
[strallc:1570031] Signal code: Invalid floating point operation (7)
[strallc:1570031] Failing at address: 0x7f58a7d48120
[strallc:1570031] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f590fc42520]
[strallc:1570031] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f58a7d48120]
[strallc:1570031] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f58a7cc8c1a]
[strallc:1570031] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f58a7d683e3]
[strallc:1570031] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f58a7a64a13]
[strallc:1570031] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f58a7b20ce5]
[strallc:1570031] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f58f98b52c3]
[strallc:1570031] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f58f98be7f9]
[strallc:1570031] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f58f985f628]
[strallc:1570031] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f58f9862c2d]
[strallc:1570031] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f58f9862ea9]
[strallc:1570031] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5910396d23]
[strallc:1570031] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5910790b0f]
[strallc:1570031] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f59107a03e5]
[strallc:1570031] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f59323e035d]
[strallc:1570031] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f59323e0585]
[strallc:1570031] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x563969e39e74]
[strallc:1570031] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f593238325b]
[strallc:1570031] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5932389223]
[strallc:1570031] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f593238b133]
[strallc:1570031] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f593238bcf7]
[strallc:1570031] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x563969e35eef]
[strallc:1570031] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f590fc29d90]
[strallc:1570031] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f590fc29e40]
[strallc:1570031] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x563969e360f5]
[strallc:1570031] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 05 06:47 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElementUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.14e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.8e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.82e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (9.76e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.51e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.24e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.02e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.58e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.32e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.74e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.55e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.39e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.73e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.19e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000216 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000192 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.54e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.82e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.86e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.77e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.13e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000148 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (8.31e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (7.13e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.47e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.33e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (4.16e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.57e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.79e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.22e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.98e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (4.11e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.53e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.45e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.52e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (7.8e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.35e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.46e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.62e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.38e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.99e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.86e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.83e-05 sec)
[strallc:1570043] *** Process received signal ***
[strallc:1570043] Signal: Floating point exception (8)
[strallc:1570043] Signal code: Invalid floating point operation (7)
[strallc:1570043] Failing at address: 0x7fac9ef48120
[strallc:1570043] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fad28442520]
[strallc:1570043] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fac9ef48120]
[strallc:1570043] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fac9eec8c1a]
[strallc:1570043] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fac9ef683e3]
[strallc:1570043] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fac9ec64a13]
[strallc:1570043] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fac9ed20ce5]
[strallc:1570043] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7facf0ab52c3]
[strallc:1570043] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7facf0abe7f9]
[strallc:1570043] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7facf0a5f628]
[strallc:1570043] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7facf0a62c2d]
[strallc:1570043] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7facf0a62ea9]
[strallc:1570043] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fad28692d23]
[strallc:1570043] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fad28f76b0f]
[strallc:1570043] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fad28f863e5]
[strallc:1570043] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fad297cd35d]
[strallc:1570043] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fad297cd585]
[strallc:1570043] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x562f3de95cb1]
[strallc:1570043] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fad2977025b]
[strallc:1570043] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fad29776223]
[strallc:1570043] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fad29778133]
[strallc:1570043] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fad29778cf7]
[strallc:1570043] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElementUnitTests(main+0x4f)[0x562f3de5a98f]
[strallc:1570043] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fad28429d90]
[strallc:1570043] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fad28429e40]
[strallc:1570043] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElementUnitTests(_start+0x25)[0x562f3de5ab95]
[strallc:1570043] *** End of error message ***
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
"runElementUnitTests" end time: Dec 05 06:47 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.0003 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.09e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.93e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5.09e-06 sec)

Total Time: 0.000457 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 05 06:47 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runTensorNormUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.89e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000335 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000175 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000157 sec)

Total Time: 0.00076 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 05 06:47 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.94e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.68e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.51e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.51e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.89e-05 sec)

Total Time: 0.000293 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 05 06:47 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runThermostaticUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.71e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000144 sec)
[strallc:1570091] *** Process received signal ***
[strallc:1570091] Signal: Floating point exception (8)
[strallc:1570091] Signal code: Invalid floating point operation (7)
[strallc:1570091] Failing at address: 0x7fbd95948120
[strallc:1570091] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbdfd842520]
[strallc:1570091] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbd95948120]
[strallc:1570091] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbd958c8c1a]
[strallc:1570091] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbd959683e3]
[strallc:1570091] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbd95664a13]
[strallc:1570091] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbd95720ce5]
[strallc:1570091] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbde74b52c3]
[strallc:1570091] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbde74be7f9]
[strallc:1570091] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbde745f628]
[strallc:1570091] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbde7462c2d]
[strallc:1570091] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbde7462ea9]
[strallc:1570091] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbdfdf96d23]
[strallc:1570091] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbdfe390b0f]
[strallc:1570091] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbdfe3a03e5]
[strallc:1570091] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbe1ffd435d]
[strallc:1570091] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbe1ffd4585]
[strallc:1570091] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f96a991488]
[strallc:1570091] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbe1ff7725b]
[strallc:1570091] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbe1ff7d223]
[strallc:1570091] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbe1ff7f133]
[strallc:1570091] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbe1ff7fcf7]
[strallc:1570091] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55f96a97f92f]
[strallc:1570091] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbdfd829d90]
[strallc:1570091] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbdfd829e40]
[strallc:1570091] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55f96a97fb35]
[strallc:1570091] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 05 06:47 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElastostaticUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.06e-06)

Running unit tests ...

[strallc:1570103] *** Process received signal ***
[strallc:1570103] Signal: Floating point exception (8)
[strallc:1570103] Signal code: Invalid floating point operation (7)
[strallc:1570103] Failing at address: 0x7fccd9748120
[strallc:1570103] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcd41642520]
[strallc:1570103] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fccd9748120]
[strallc:1570103] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fccd96c8c1a]
[strallc:1570103] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fccd97683e3]
[strallc:1570103] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fccd9464a13]
[strallc:1570103] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fccd9520ce5]
[strallc:1570103] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcd012b52c3]
[strallc:1570103] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcd012be7f9]
[strallc:1570103] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcd0125f628]
[strallc:1570103] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcd01262c2d]
[strallc:1570103] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcd01262ea9]
[strallc:1570103] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcd41ccbd23]
[strallc:1570103] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcd41d49b0f]
[strallc:1570103] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcd41d593e5]
[strallc:1570103] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcd63d0235d]
[strallc:1570103] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcd63d02585]
[strallc:1570103] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d69bcd41f3]
[strallc:1570103] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcd429c425b]
[strallc:1570103] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcd429ca223]
[strallc:1570103] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcd429cc133]
[strallc:1570103] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcd429cccf7]
[strallc:1570103] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55d69bcc213f]
[strallc:1570103] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcd41629d90]
[strallc:1570103] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcd41629e40]
[strallc:1570103] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55d69bcc2345]
[strallc:1570103] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 05 06:47 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.74e-06)

Running unit tests ...

[strallc:1570115] *** Process received signal ***
[strallc:1570115] Signal: Floating point exception (8)
[strallc:1570115] Signal code: Invalid floating point operation (7)
[strallc:1570115] Failing at address: 0x7f7eb3348120
[strallc:1570115] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7f1b242520]
[strallc:1570115] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7eb3348120]
[strallc:1570115] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7eb32c8c1a]
[strallc:1570115] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7eb33683e3]
[strallc:1570115] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7eb3064a13]
[strallc:1570115] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7eb3120ce5]
[strallc:1570115] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7f04eb52c3]
[strallc:1570115] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7f04ebe7f9]
[strallc:1570115] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7f04e5f628]
[strallc:1570115] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7f04e62c2d]
[strallc:1570115] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7f04e62ea9]
[strallc:1570115] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7f1c905d23]
[strallc:1570115] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7f1bd90b0f]
[strallc:1570115] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7f1bda03e5]
[strallc:1570115] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7f3daa035d]
[strallc:1570115] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7f3daa0585]
[strallc:1570115] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f62cfb9863]
[strallc:1570115] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7f1c9c425b]
[strallc:1570115] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7f1c9ca223]
[strallc:1570115] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7f1c9cc133]
[strallc:1570115] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7f1c9cccf7]
[strallc:1570115] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55f62cfa5d5f]
[strallc:1570115] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7f1b229d90]
[strallc:1570115] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7f1b229e40]
[strallc:1570115] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55f62cfa5f65]
[strallc:1570115] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 05 06:47 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runThermoelasticUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

[strallc:1570127] *** Process received signal ***
[strallc:1570127] Signal: Floating point exception (8)
[strallc:1570127] Signal code: Invalid floating point operation (7)
[strallc:1570127] Failing at address: 0x7fb7fc548120
[strallc:1570127] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb864442520]
[strallc:1570127] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb7fc548120]
[strallc:1570127] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb7fc4c8c1a]
[strallc:1570127] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb7fc5683e3]
[strallc:1570127] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb7fc264a13]
[strallc:1570127] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb7fc320ce5]
[strallc:1570127] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb84e0b52c3]
[strallc:1570127] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb84e0be7f9]
[strallc:1570127] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb84e05f628]
[strallc:1570127] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb84e062c2d]
[strallc:1570127] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb84e062ea9]
[strallc:1570127] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb865ac6d23]
[strallc:1570127] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb864f90b0f]
[strallc:1570127] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb864fa03e5]
[strallc:1570127] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fb886c4f605]
[strallc:1570127] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55df0da459e4]
[strallc:1570127] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb865bc425b]
[strallc:1570127] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb865bca223]
[strallc:1570127] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb865bcc133]
[strallc:1570127] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb865bcccf7]
[strallc:1570127] [20] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55df0da4137f]
[strallc:1570127] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb864429d90]
[strallc:1570127] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb864429e40]
[strallc:1570127] [23] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55df0da41585]
[strallc:1570127] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 05 06:47 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runAugLagStressUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.83e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000144 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.16e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (0.000131 sec)
[strallc:1570139] *** Process received signal ***
[strallc:1570139] Signal: Floating point exception (8)
[strallc:1570139] Signal code: Invalid floating point operation (7)
[strallc:1570139] Failing at address: 0x7f68a6f48120
[strallc:1570139] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6905242520]
[strallc:1570139] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f68a6f48120]
[strallc:1570139] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f68a6ec8c1a]
[strallc:1570139] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f68a6f683e3]
[strallc:1570139] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f68a6c64a13]
[strallc:1570139] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f68a6d20ce5]
[strallc:1570139] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f68f4cb52c3]
[strallc:1570139] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f68f4cbe7f9]
[strallc:1570139] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f68f4c5f628]
[strallc:1570139] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f68f4c62c2d]
[strallc:1570139] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f68f4c62ea9]
[strallc:1570139] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f690ab05d23]
[strallc:1570139] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6906549b0f]
[strallc:1570139] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f69065593e5]
[strallc:1570139] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f693195635d]
[strallc:1570139] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6931956585]
[strallc:1570139] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55f58202680e]
[strallc:1570139] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f690abc425b]
[strallc:1570139] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f690abca223]
[strallc:1570139] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f690abcc133]
[strallc:1570139] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f690abcccf7]
[strallc:1570139] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f582014a6f]
[strallc:1570139] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6905229d90]
[strallc:1570139] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6905229e40]
[strallc:1570139] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f582014c75]
[strallc:1570139] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 05 06:47 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElectrostaticsUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.43e-06)

Running unit tests ...

[strallc:1570151] *** Process received signal ***
[strallc:1570151] Signal: Floating point exception (8)
[strallc:1570151] Signal code: Invalid floating point operation (7)
[strallc:1570151] Failing at address: 0x7f09b1f48120
[strallc:1570151] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0a19e42520]
[strallc:1570151] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f09b1f48120]
[strallc:1570151] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f09b1ec8c1a]
[strallc:1570151] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f09b1f683e3]
[strallc:1570151] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f09b1c64a13]
[strallc:1570151] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f09b1d20ce5]
[strallc:1570151] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0a03ab52c3]
[strallc:1570151] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0a03abe7f9]
[strallc:1570151] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0a03a5f628]
[strallc:1570151] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0a03a62c2d]
[strallc:1570151] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0a03a62ea9]
[strallc:1570151] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0a1b505d23]
[strallc:1570151] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0a1a990b0f]
[strallc:1570151] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0a1a9a03e5]
[strallc:1570151] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0a3c6c535d]
[strallc:1570151] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0a3c6c5585]
[strallc:1570151] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5591b8d72b78]
[strallc:1570151] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0a1b5c425b]
[strallc:1570151] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0a1b5ca223]
[strallc:1570151] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0a1b5cc133]
[strallc:1570151] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0a1b5cccf7]
[strallc:1570151] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5591b8d6ccaf]
[strallc:1570151] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0a19e29d90]
[strallc:1570151] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0a19e29e40]
[strallc:1570151] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5591b8d6ceb5]
[strallc:1570151] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 05 06:47 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElectroelasticUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.22e-06)

Running unit tests ...

[strallc:1570163] *** Process received signal ***
[strallc:1570163] Signal: Floating point exception (8)
[strallc:1570163] Signal code: Invalid floating point operation (7)
[strallc:1570163] Failing at address: 0x7fd0db148120
[strallc:1570163] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd143042520]
[strallc:1570163] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd0db148120]
[strallc:1570163] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd0db0c8c1a]
[strallc:1570163] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd0db1683e3]
[strallc:1570163] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd0dae64a13]
[strallc:1570163] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd0daf20ce5]
[strallc:1570163] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd12ccb52c3]
[strallc:1570163] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd12ccbe7f9]
[strallc:1570163] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd12cc5f628]
[strallc:1570163] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd12cc62c2d]
[strallc:1570163] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd12cc62ea9]
[strallc:1570163] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd144705d23]
[strallc:1570163] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd143b90b0f]
[strallc:1570163] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd143ba03e5]
[strallc:1570163] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd1658c035d]
[strallc:1570163] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd1658c0585]
[strallc:1570163] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x5642fd4b0960]
[strallc:1570163] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd1447c425b]
[strallc:1570163] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd1447ca223]
[strallc:1570163] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd1447cc133]
[strallc:1570163] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd1447cccf7]
[strallc:1570163] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5642fd4ad8ff]
[strallc:1570163] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd143029d90]
[strallc:1570163] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd143029e40]
[strallc:1570163] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5642fd4adb05]
[strallc:1570163] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 05 06:47 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.02e-06)

Running unit tests ...

[strallc:1570175] *** Process received signal ***
[strallc:1570175] Signal: Floating point exception (8)
[strallc:1570175] Signal code: Invalid floating point operation (7)
[strallc:1570175] Failing at address: 0x7f43ebb48120
[strallc:1570175] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4453a42520]
[strallc:1570175] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f43ebb48120]
[strallc:1570175] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f43ebac8c1a]
[strallc:1570175] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f43ebb683e3]
[strallc:1570175] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f43eb864a13]
[strallc:1570175] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f43eb920ce5]
[strallc:1570175] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f443d6b52c3]
[strallc:1570175] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f443d6be7f9]
[strallc:1570175] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f443d65f628]
[strallc:1570175] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f443d662c2d]
[strallc:1570175] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f443d662ea9]
[strallc:1570175] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4454196d23]
[strallc:1570175] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4454590b0f]
[strallc:1570175] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f44545a03e5]
[strallc:1570175] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f44761b8605]
[strallc:1570175] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x5598460db7c3]
[strallc:1570175] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f447615f25b]
[strallc:1570175] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4476165223]
[strallc:1570175] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4476167133]
[strallc:1570175] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4476167cf7]
[strallc:1570175] [20] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5598460d84cf]
[strallc:1570175] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4453a29d90]
[strallc:1570175] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4453a29e40]
[strallc:1570175] [23] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5598460d86d5]
[strallc:1570175] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 05 06:47 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.99e-06)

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
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000054 s
             total time spent:                                  0.000067 s

TachoSolver: Release
====================
[Passed] (0.000973 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000314 sec)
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
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.000523 sec)
[strallc:1570187] *** Process received signal ***
[strallc:1570187] Signal: Floating point exception (8)
[strallc:1570187] Signal code: Invalid floating point operation (7)
[strallc:1570187] Failing at address: 0x7f8e45548120
[strallc:1570187] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8eaac42520]
[strallc:1570187] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8e45548120]
[strallc:1570187] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8e454c8c1a]
[strallc:1570187] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8e455683e3]
[strallc:1570187] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8e45264a13]
[strallc:1570187] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8e45320ce5]
[strallc:1570187] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8e6c6b52c3]
[strallc:1570187] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8e6c6be7f9]
[strallc:1570187] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8e6c65f628]
[strallc:1570187] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8e6c662c2d]
[strallc:1570187] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8e6c662ea9]
[strallc:1570187] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8eaea52d23]
[strallc:1570187] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8eab790b0f]
[strallc:1570187] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8eab7a03e5]
[strallc:1570187] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f8ed00cc35d]
[strallc:1570187] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8ed00cc585]
[strallc:1570187] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x556fc4d540f6]
[strallc:1570187] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8eaeb3125b]
[strallc:1570187] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8eaeb37223]
[strallc:1570187] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8eaeb39133]
[strallc:1570187] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8eaeb39cf7]
[strallc:1570187] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x556fc4d39adf]
[strallc:1570187] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8eaac29d90]
[strallc:1570187] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8eaac29e40]
[strallc:1570187] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x556fc4d39ce5]
[strallc:1570187] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 05 06:47 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.92e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.00019 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000125 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000181 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000175 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000128 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000121 sec)
[strallc:1570199] *** Process received signal ***
[strallc:1570199] Signal: Floating point exception (8)
[strallc:1570199] Signal code: Invalid floating point operation (7)
[strallc:1570199] Failing at address: 0x7f9985948120
[strallc:1570199] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f99e3c42520]
[strallc:1570199] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9985948120]
[strallc:1570199] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f99858c8c1a]
[strallc:1570199] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f99859683e3]
[strallc:1570199] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9985664a13]
[strallc:1570199] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9985720ce5]
[strallc:1570199] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f99d36b52c3]
[strallc:1570199] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f99d36be7f9]
[strallc:1570199] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f99d365f628]
[strallc:1570199] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f99d3662c2d]
[strallc:1570199] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f99d3662ea9]
[strallc:1570199] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f99e4f96d23]
[strallc:1570199] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f99e9149b0f]
[strallc:1570199] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f99e91593e5]
[strallc:1570199] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f9a103ec35d]
[strallc:1570199] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9a103ec585]
[strallc:1570199] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5603f3f4ae09]
[strallc:1570199] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9a1038f25b]
[strallc:1570199] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9a10395223]
[strallc:1570199] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9a10397133]
[strallc:1570199] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9a10397cf7]
[strallc:1570199] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x5603f3f3fe1f]
[strallc:1570199] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f99e3c29d90]
[strallc:1570199] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f99e3c29e40]
[strallc:1570199] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x5603f3f40025]
[strallc:1570199] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 05 06:47 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

[strallc:1570211] *** Process received signal ***
[strallc:1570211] Signal: Floating point exception (8)
[strallc:1570211] Signal code: Invalid floating point operation (7)
[strallc:1570211] Failing at address: 0x7f8952348120
[strallc:1570211] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f89b0642520]
[strallc:1570211] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8952348120]
[strallc:1570211] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f89522c8c1a]
[strallc:1570211] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f89523683e3]
[strallc:1570211] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8952064a13]
[strallc:1570211] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8952120ce5]
[strallc:1570211] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f89a00b52c3]
[strallc:1570211] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f89a00be7f9]
[strallc:1570211] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f89a005f628]
[strallc:1570211] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f89a0062c2d]
[strallc:1570211] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f89a0062ea9]
[strallc:1570211] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f89b5f05d23]
[strallc:1570211] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f89b1949b0f]
[strallc:1570211] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f89b19593e5]
[strallc:1570211] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f89dce0e35d]
[strallc:1570211] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f89dce0e585]
[strallc:1570211] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55da44562e95]
[strallc:1570211] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f89b5fc425b]
[strallc:1570211] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f89b5fca223]
[strallc:1570211] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f89b5fcc133]
[strallc:1570211] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f89b5fcccf7]
[strallc:1570211] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55da44558fef]
[strallc:1570211] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f89b0629d90]
[strallc:1570211] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f89b0629e40]
[strallc:1570211] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55da445591f5]
[strallc:1570211] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 05 06:47 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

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
             time for copying A into supernodes:                0.000085 s
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000144 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000055 s
             total time spent:                                  0.000068 s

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000022 s
             total time spent:                                  0.000032 s

TachoSolver: Release
====================
[Passed] (0.695 sec)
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
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000060 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000060 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000058 s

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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000084 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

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
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             total time spent:                                  0.000051 s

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
[Passed] (0.241 sec)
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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000018 s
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
[Passed] (0.0311 sec)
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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000062 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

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
             time for numeric solve:                            0.000040 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.000115 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000062 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000041 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
[Passed] (0.24 sec)

Total Time: 1.26 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.44 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 05 06:47 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000155 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.66e-05 sec)
[strallc:1570235] *** Process received signal ***
[strallc:1570235] Signal: Floating point exception (8)
[strallc:1570235] Signal code: Invalid floating point operation (7)
[strallc:1570235] Failing at address: 0x7f8848348120
[strallc:1570235] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f88b0242520]
[strallc:1570235] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8848348120]
[strallc:1570235] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f88482c8c1a]
[strallc:1570235] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f88483683e3]
[strallc:1570235] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8848064a13]
[strallc:1570235] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8848120ce5]
[strallc:1570235] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8899eb52c3]
[strallc:1570235] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8899ebe7f9]
[strallc:1570235] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8899e5f628]
[strallc:1570235] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8899e62c2d]
[strallc:1570235] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8899e62ea9]
[strallc:1570235] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f88b0dddd23]
[strallc:1570235] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f88b1549b0f]
[strallc:1570235] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f88b15593e5]
[strallc:1570235] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f88d2ad835d]
[strallc:1570235] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f88d2ad8585]
[strallc:1570235] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5598e2ab4e0b]
[strallc:1570235] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f88d294825b]
[strallc:1570235] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f88d294e223]
[strallc:1570235] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f88d2950133]
[strallc:1570235] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f88d2950cf7]
[strallc:1570235] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5598e2a9e2cf]
[strallc:1570235] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f88b0229d90]
[strallc:1570235] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f88b0229e40]
[strallc:1570235] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5598e2a9e4d5]
[strallc:1570235] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 05 06:47 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.63e-06)

Running unit tests ...

[strallc:1570247] *** Process received signal ***
[strallc:1570247] Signal: Floating point exception (8)
[strallc:1570247] Signal code: Invalid floating point operation (7)
[strallc:1570247] Failing at address: 0x7f26bc148120
[strallc:1570247] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2724042520]
[strallc:1570247] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f26bc148120]
[strallc:1570247] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f26bc0c8c1a]
[strallc:1570247] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f26bc1683e3]
[strallc:1570247] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f26bbe64a13]
[strallc:1570247] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f26bbf20ce5]
[strallc:1570247] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f270dcb52c3]
[strallc:1570247] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f270dcbe7f9]
[strallc:1570247] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f270dc5f628]
[strallc:1570247] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f270dc62c2d]
[strallc:1570247] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f270dc62ea9]
[strallc:1570247] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2724796d23]
[strallc:1570247] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2724b90b0f]
[strallc:1570247] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2724ba03e5]
[strallc:1570247] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f27467d435d]
[strallc:1570247] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f27467d4585]
[strallc:1570247] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x556f70251d01]
[strallc:1570247] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f274677725b]
[strallc:1570247] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f274677d223]
[strallc:1570247] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f274677f133]
[strallc:1570247] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f274677fcf7]
[strallc:1570247] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x556f7022e92f]
[strallc:1570247] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2724029d90]
[strallc:1570247] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2724029e40]
[strallc:1570247] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x556f7022eb35]
[strallc:1570247] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 05 06:47 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-06)

Running unit tests ...

[strallc:1570259] *** Process received signal ***
[strallc:1570259] Signal: Floating point exception (8)
[strallc:1570259] Signal code: Invalid floating point operation (7)
[strallc:1570259] Failing at address: 0x7f07f5f48120
[strallc:1570259] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0854242520]
[strallc:1570259] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f07f5f48120]
[strallc:1570259] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f07f5ec8c1a]
[strallc:1570259] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f07f5f683e3]
[strallc:1570259] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f07f5c64a13]
[strallc:1570259] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f07f5d20ce5]
[strallc:1570259] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0843cb52c3]
[strallc:1570259] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0843cbe7f9]
[strallc:1570259] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0843c5f628]
[strallc:1570259] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0843c62c2d]
[strallc:1570259] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0843c62ea9]
[strallc:1570259] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0859acbd23]
[strallc:1570259] [12] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0859b49b0f]
[strallc:1570259] [13] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0859b593e5]
[strallc:1570259] [14] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0880a8735d]
[strallc:1570259] [15] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0880a87585]
[strallc:1570259] [16] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x559b442c8ad3]
[strallc:1570259] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f085f9c425b]
[strallc:1570259] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f085f9ca223]
[strallc:1570259] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f085f9cc133]
[strallc:1570259] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bnicvcxmztgk2zeilcrjromtrsdzdsz6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f085f9cccf7]
[strallc:1570259] [21] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x559b442b71ff]
[strallc:1570259] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0854229d90]
[strallc:1570259] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0854229e40]
[strallc:1570259] [24] /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x559b442b7405]
[strallc:1570259] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 05 06:47 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runTachoSolverUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.23e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.8051e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.746e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000076 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000131 s

ExternalInterface:: factorize time 0.000168791
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000069 s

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

tacho:: solve time (10) = 0.000400472
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000014 s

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
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000340185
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

ExternalInterface:: analyze time 5.0005e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.3e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000050 s

ExternalInterface:: factorize time 6.385e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000040 s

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
             total time spent:                                  0.000023 s

tacho:: solve time (10) = 0.000379254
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
             time for numeric solve:                            0.000017 s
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

tacho:: solve time (10) = 0.000355523
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00237 sec)

Total Time: 0.00246 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 05 06:47 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests
"runMeshMapUnitTests" start time: Dec 05 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-05)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0118 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00742 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00457 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00218 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00649 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000168 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.93e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00615 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00605 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00566 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00296 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00673 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00628 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00349 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00671 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.215 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.15 sec)

Total Time: 8.48 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.60 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 05 06:48 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-aatk3us/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 05 06:48 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.6e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.7e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000627 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 05 06:48 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 05 06:48 MST
