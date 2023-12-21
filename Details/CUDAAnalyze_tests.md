Start testing: Dec 21 07:06 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 21 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.05e-06)

Running unit tests ...

[strallc:1888556] *** Process received signal ***
[strallc:1888556] Signal: Floating point exception (8)
[strallc:1888556] Signal code: Invalid floating point operation (7)
[strallc:1888556] Failing at address: 0x7f4060f48120
[strallc:1888556] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f40c8e42520]
[strallc:1888556] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4060f48120]
[strallc:1888556] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4060ec8c1a]
[strallc:1888556] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4060f683e3]
[strallc:1888556] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4060c64a13]
[strallc:1888556] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4060d20ce5]
[strallc:1888556] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f40b2ab52c3]
[strallc:1888556] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f40b2abe7f9]
[strallc:1888556] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f40b2a5f628]
[strallc:1888556] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f40b2a62c2d]
[strallc:1888556] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f40b2a62ea9]
[strallc:1888556] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f40c99ddd23]
[strallc:1888556] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f40ca149b0f]
[strallc:1888556] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f40ca1593e5]
[strallc:1888556] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f40eb5ef35d]
[strallc:1888556] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f40eb5ef585]
[strallc:1888556] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_20b68aad_188046618createSquareMatrixEv+0xfa)[0x56263d56094a]
[strallc:1888556] [17] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x56263d5621bd]
[strallc:1888556] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f40eb45f25b]
[strallc:1888556] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f40eb465223]
[strallc:1888556] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f40eb467133]
[strallc:1888556] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f40eb467cf7]
[strallc:1888556] [22] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x56263d52c35f]
[strallc:1888556] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f40c8e29d90]
[strallc:1888556] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f40c8e29e40]
[strallc:1888556] [25] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x56263d52c565]
[strallc:1888556] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 21 07:06 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runBLASUnitTests" start time: Dec 21 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.31e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.00018 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.05e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.661 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.43e-05 sec)
[strallc:1888568] *** Process received signal ***
[strallc:1888568] Signal: Floating point exception (8)
[strallc:1888568] Signal code: Invalid floating point operation (7)
[strallc:1888568] Failing at address: 0x7f5e04548120
[strallc:1888568] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5e84242520]
[strallc:1888568] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5e04548120]
[strallc:1888568] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5e044c8c1a]
[strallc:1888568] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5e045683e3]
[strallc:1888568] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5e04264a13]
[strallc:1888568] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5e04320ce5]
[strallc:1888568] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5e06cb52c3]
[strallc:1888568] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5e06cbe7f9]
[strallc:1888568] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5e06c5f628]
[strallc:1888568] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5e06c62c2d]
[strallc:1888568] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5e06c62ea9]
[strallc:1888568] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5e84870d23]
[strallc:1888568] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5e84d90b0f]
[strallc:1888568] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5e84da03e5]
[strallc:1888568] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5e8f28d35d]
[strallc:1888568] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5e8f28d585]
[strallc:1888568] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x561a0b45eda8]
[strallc:1888568] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5e895c425b]
[strallc:1888568] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5e895ca223]
[strallc:1888568] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5e895cc133]
[strallc:1888568] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5e895cccf7]
[strallc:1888568] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BLASUnitTests(main+0x4f)[0x561a0b45d08f]
[strallc:1888568] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5e84229d90]
[strallc:1888568] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5e84229e40]
[strallc:1888568] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BLASUnitTests(_start+0x25)[0x561a0b45d295]
[strallc:1888568] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.80 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 21 07:06 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElectroThermalUnitTests" start time: Dec 21 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

[strallc:1888580] *** Process received signal ***
[strallc:1888580] Signal: Floating point exception (8)
[strallc:1888580] Signal code: Invalid floating point operation (7)
[strallc:1888580] Failing at address: 0x7facc9348120
[strallc:1888580] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fad31242520]
[strallc:1888580] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7facc9348120]
[strallc:1888580] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7facc92c8c1a]
[strallc:1888580] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7facc93683e3]
[strallc:1888580] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7facc9064a13]
[strallc:1888580] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7facc9120ce5]
[strallc:1888580] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fad1aeb52c3]
[strallc:1888580] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fad1aebe7f9]
[strallc:1888580] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fad1ae5f628]
[strallc:1888580] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fad1ae62c2d]
[strallc:1888580] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fad1ae62ea9]
[strallc:1888580] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fad32905d23]
[strallc:1888580] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fad31d90b0f]
[strallc:1888580] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fad31da03e5]
[strallc:1888580] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fad539aa35d]
[strallc:1888580] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fad539aa585]
[strallc:1888580] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x559c8988c0a2]
[strallc:1888580] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fad329c425b]
[strallc:1888580] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fad329ca223]
[strallc:1888580] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fad329cc133]
[strallc:1888580] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fad329cccf7]
[strallc:1888580] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x559c898842ef]
[strallc:1888580] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fad31229d90]
[strallc:1888580] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fad31229e40]
[strallc:1888580] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x559c898844f5]
[strallc:1888580] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 21 07:06 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 21 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.16e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.0003 sec)
[strallc:1888593] *** Process received signal ***
[strallc:1888593] Signal: Floating point exception (8)
[strallc:1888593] Signal code: Invalid floating point operation (7)
[strallc:1888593] Failing at address: 0x7f975e548120
[strallc:1888593] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f97c6442520]
[strallc:1888593] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f975e548120]
[strallc:1888593] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f975e4c8c1a]
[strallc:1888593] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f975e5683e3]
[strallc:1888593] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f975e264a13]
[strallc:1888593] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f975e320ce5]
[strallc:1888593] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f97b00b52c3]
[strallc:1888593] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f97b00be7f9]
[strallc:1888593] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f97b005f628]
[strallc:1888593] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f97b0062c2d]
[strallc:1888593] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f97b0062ea9]
[strallc:1888593] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f97c6acbd23]
[strallc:1888593] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f97c6b49b0f]
[strallc:1888593] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f97c6b593e5]
[strallc:1888593] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f97e8a8035d]
[strallc:1888593] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97e8a80585]
[strallc:1888593] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55bb38145408]
[strallc:1888593] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f97c77c425b]
[strallc:1888593] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f97c77ca223]
[strallc:1888593] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f97c77cc133]
[strallc:1888593] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f97c77cccf7]
[strallc:1888593] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55bb3813c8ff]
[strallc:1888593] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f97c6429d90]
[strallc:1888593] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f97c6429e40]
[strallc:1888593] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55bb3813cb05]
[strallc:1888593] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 21 07:07 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.08e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000149 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000105 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.79e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.86e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.27e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.65e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.18e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.05e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000106 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.01e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.58e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.47e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.43e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.39e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.27e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.28e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)

Total Time: 0.00147 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 21 07:07 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000361 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.22e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000248 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000973 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000157 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000964 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000428 sec)

Total Time: 0.0035 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 21 07:07 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runMaterialBasisUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000217 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.42e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.00015 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000118 sec)

Total Time: 0.000643 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 21 07:07 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runReadDataUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.87e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (2.07e-05 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.75e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.3e-05 sec)
[strallc:1888641] *** Process received signal ***
[strallc:1888641] Signal: Floating point exception (8)
[strallc:1888641] Signal code: Invalid floating point operation (7)
[strallc:1888641] Failing at address: 0x7fd430748120
[strallc:1888641] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd498642520]
[strallc:1888641] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd430748120]
[strallc:1888641] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd4306c8c1a]
[strallc:1888641] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd4307683e3]
[strallc:1888641] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd430464a13]
[strallc:1888641] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd430520ce5]
[strallc:1888641] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd4822b52c3]
[strallc:1888641] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd4822be7f9]
[strallc:1888641] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd48225f628]
[strallc:1888641] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd482262c2d]
[strallc:1888641] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd482262ea9]
[strallc:1888641] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd499cc6d23]
[strallc:1888641] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd499190b0f]
[strallc:1888641] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd4991a03e5]
[strallc:1888641] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd4bac4135d]
[strallc:1888641] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd4bac41585]
[strallc:1888641] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55cf9aac63c7]
[strallc:1888641] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd499dc425b]
[strallc:1888641] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd499dca223]
[strallc:1888641] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd499dcc133]
[strallc:1888641] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd499dcccf7]
[strallc:1888641] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ReadDataUnitTests(main+0x4f)[0x55cf9aac0eef]
[strallc:1888641] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd498629d90]
[strallc:1888641] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd498629e40]
[strallc:1888641] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ReadDataUnitTests(_start+0x25)[0x55cf9aac10f5]
[strallc:1888641] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 21 07:07 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.48e-06)

Running unit tests ...

[strallc:1888653] *** Process received signal ***
[strallc:1888653] Signal: Floating point exception (8)
[strallc:1888653] Signal code: Invalid floating point operation (7)
[strallc:1888653] Failing at address: 0x7fee17948120
[strallc:1888653] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fee7f842520]
[strallc:1888653] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fee17948120]
[strallc:1888653] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fee178c8c1a]
[strallc:1888653] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fee179683e3]
[strallc:1888653] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fee17664a13]
[strallc:1888653] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fee17720ce5]
[strallc:1888653] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fee694b52c3]
[strallc:1888653] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fee694be7f9]
[strallc:1888653] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fee6945f628]
[strallc:1888653] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fee69462c2d]
[strallc:1888653] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fee69462ea9]
[strallc:1888653] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fee7ff96d23]
[strallc:1888653] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fee80390b0f]
[strallc:1888653] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fee803a03e5]
[strallc:1888653] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7feea1f4435d]
[strallc:1888653] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feea1f44585]
[strallc:1888653] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x555f437c5e74]
[strallc:1888653] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7feea1ee725b]
[strallc:1888653] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7feea1eed223]
[strallc:1888653] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7feea1eef133]
[strallc:1888653] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7feea1eefcf7]
[strallc:1888653] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x555f437c1eef]
[strallc:1888653] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fee7f829d90]
[strallc:1888653] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fee7f829e40]
[strallc:1888653] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x555f437c20f5]
[strallc:1888653] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 21 07:07 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElementUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.83e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.58e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.3e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000117 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.53e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.86e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.72e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.06e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.12e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.58e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.79e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.58e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.28e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.75e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000174 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.95e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.38e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.62e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.67e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.87e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.74e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.92e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.23e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.9e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (4.08e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.7e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.8e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.1e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (3.06e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (4.07e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.4e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.01e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.29e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.61e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.04e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.32e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.48e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.18e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.53e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.55e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.14e-05 sec)
[strallc:1888665] *** Process received signal ***
[strallc:1888665] Signal: Floating point exception (8)
[strallc:1888665] Signal code: Invalid floating point operation (7)
[strallc:1888665] Failing at address: 0x7f901b748120
[strallc:1888665] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f90a4c42520]
[strallc:1888665] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f901b748120]
[strallc:1888665] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f901b6c8c1a]
[strallc:1888665] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f901b7683e3]
[strallc:1888665] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f901b464a13]
[strallc:1888665] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f901b520ce5]
[strallc:1888665] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f906d2b52c3]
[strallc:1888665] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f906d2be7f9]
[strallc:1888665] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f906d25f628]
[strallc:1888665] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f906d262c2d]
[strallc:1888665] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f906d262ea9]
[strallc:1888665] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f90a4e70d23]
[strallc:1888665] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f90a5349b0f]
[strallc:1888665] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f90a53593e5]
[strallc:1888665] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f90a5f1135d]
[strallc:1888665] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f90a5f11585]
[strallc:1888665] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x556e95bcccb1]
[strallc:1888665] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f90a5a9125b]
[strallc:1888665] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f90a5a97223]
[strallc:1888665] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f90a5a99133]
[strallc:1888665] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f90a5a99cf7]
[strallc:1888665] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElementUnitTests(main+0x4f)[0x556e95b9198f]
[strallc:1888665] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f90a4c29d90]
[strallc:1888665] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f90a4c29e40]
[strallc:1888665] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElementUnitTests(_start+0x25)[0x556e95b91b95]
[strallc:1888665] *** End of error message ***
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
"runElementUnitTests" end time: Dec 21 07:07 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000281 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.77e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.83e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.69e-06 sec)

Total Time: 0.000439 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 21 07:07 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runTensorNormUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000329 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000172 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000156 sec)

Total Time: 0.000747 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 21 07:07 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.48e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (4.19e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.67e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.52e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.5e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.04e-05 sec)

Total Time: 0.000309 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 21 07:07 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runThermostaticUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000157 sec)
[strallc:1888713] *** Process received signal ***
[strallc:1888713] Signal: Floating point exception (8)
[strallc:1888713] Signal code: Invalid floating point operation (7)
[strallc:1888713] Failing at address: 0x7fdae3f48120
[strallc:1888713] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdb4be42520]
[strallc:1888713] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdae3f48120]
[strallc:1888713] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdae3ec8c1a]
[strallc:1888713] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdae3f683e3]
[strallc:1888713] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdae3c64a13]
[strallc:1888713] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdae3d20ce5]
[strallc:1888713] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdb35ab52c3]
[strallc:1888713] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdb35abe7f9]
[strallc:1888713] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdb35a5f628]
[strallc:1888713] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdb35a62c2d]
[strallc:1888713] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdb35a62ea9]
[strallc:1888713] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdb4c4cbd23]
[strallc:1888713] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdb4c549b0f]
[strallc:1888713] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdb4c5593e5]
[strallc:1888713] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fdb6e45235d]
[strallc:1888713] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdb6e452585]
[strallc:1888713] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x558e718b34f8]
[strallc:1888713] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdb4d1c425b]
[strallc:1888713] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdb4d1ca223]
[strallc:1888713] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdb4d1cc133]
[strallc:1888713] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdb4d1cccf7]
[strallc:1888713] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermostaticUnitTests(main+0x4f)[0x558e718a196f]
[strallc:1888713] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdb4be29d90]
[strallc:1888713] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdb4be29e40]
[strallc:1888713] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermostaticUnitTests(_start+0x25)[0x558e718a1b75]
[strallc:1888713] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 21 07:07 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElastostaticUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.33e-06)

Running unit tests ...

[strallc:1888725] *** Process received signal ***
[strallc:1888725] Signal: Floating point exception (8)
[strallc:1888725] Signal code: Invalid floating point operation (7)
[strallc:1888725] Failing at address: 0x7f54d9f48120
[strallc:1888725] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5541e42520]
[strallc:1888725] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f54d9f48120]
[strallc:1888725] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f54d9ec8c1a]
[strallc:1888725] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f54d9f683e3]
[strallc:1888725] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f54d9c64a13]
[strallc:1888725] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f54d9d20ce5]
[strallc:1888725] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f552bab52c3]
[strallc:1888725] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f552babe7f9]
[strallc:1888725] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f552ba5f628]
[strallc:1888725] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f552ba62c2d]
[strallc:1888725] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f552ba62ea9]
[strallc:1888725] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5543505d23]
[strallc:1888725] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5542990b0f]
[strallc:1888725] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f55429a03e5]
[strallc:1888725] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f55645e135d]
[strallc:1888725] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f55645e1585]
[strallc:1888725] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5627f9d9f1f3]
[strallc:1888725] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f55435c425b]
[strallc:1888725] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f55435ca223]
[strallc:1888725] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f55435cc133]
[strallc:1888725] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f55435cccf7]
[strallc:1888725] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5627f9d8d13f]
[strallc:1888725] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5541e29d90]
[strallc:1888725] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5541e29e40]
[strallc:1888725] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5627f9d8d345]
[strallc:1888725] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 21 07:07 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.84e-06)

Running unit tests ...

[strallc:1888737] *** Process received signal ***
[strallc:1888737] Signal: Floating point exception (8)
[strallc:1888737] Signal code: Invalid floating point operation (7)
[strallc:1888737] Failing at address: 0x7f81c3f48120
[strallc:1888737] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f822be42520]
[strallc:1888737] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f81c3f48120]
[strallc:1888737] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f81c3ec8c1a]
[strallc:1888737] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f81c3f683e3]
[strallc:1888737] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f81c3c64a13]
[strallc:1888737] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f81c3d20ce5]
[strallc:1888737] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8215ab52c3]
[strallc:1888737] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8215abe7f9]
[strallc:1888737] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8215a5f628]
[strallc:1888737] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8215a62c2d]
[strallc:1888737] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8215a62ea9]
[strallc:1888737] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f822d505d23]
[strallc:1888737] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f822c990b0f]
[strallc:1888737] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f822c9a03e5]
[strallc:1888737] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f824e5e535d]
[strallc:1888737] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f824e5e5585]
[strallc:1888737] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d5b5ae1863]
[strallc:1888737] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f822d5c425b]
[strallc:1888737] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f822d5ca223]
[strallc:1888737] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f822d5cc133]
[strallc:1888737] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f822d5cccf7]
[strallc:1888737] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55d5b5acdd5f]
[strallc:1888737] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f822be29d90]
[strallc:1888737] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f822be29e40]
[strallc:1888737] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55d5b5acdf65]
[strallc:1888737] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 21 07:07 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runThermoelasticUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

[strallc:1888749] *** Process received signal ***
[strallc:1888749] Signal: Floating point exception (8)
[strallc:1888749] Signal code: Invalid floating point operation (7)
[strallc:1888749] Failing at address: 0x7f1801d48120
[strallc:1888749] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1869c42520]
[strallc:1888749] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1801d48120]
[strallc:1888749] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1801cc8c1a]
[strallc:1888749] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1801d683e3]
[strallc:1888749] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1801a64a13]
[strallc:1888749] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1801b20ce5]
[strallc:1888749] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f18538b52c3]
[strallc:1888749] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f18538be7f9]
[strallc:1888749] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f185385f628]
[strallc:1888749] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1853862c2d]
[strallc:1888749] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1853862ea9]
[strallc:1888749] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f186a396d23]
[strallc:1888749] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f186a790b0f]
[strallc:1888749] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f186a7a03e5]
[strallc:1888749] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f188c2de605]
[strallc:1888749] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55f54e1b89e4]
[strallc:1888749] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f188c28525b]
[strallc:1888749] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f188c28b223]
[strallc:1888749] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f188c28d133]
[strallc:1888749] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f188c28dcf7]
[strallc:1888749] [20] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55f54e1b437f]
[strallc:1888749] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1869c29d90]
[strallc:1888749] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1869c29e40]
[strallc:1888749] [23] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55f54e1b4585]
[strallc:1888749] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 21 07:07 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runAugLagStressUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.41e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000129 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.52e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.69e-05 sec)
[strallc:1888761] *** Process received signal ***
[strallc:1888761] Signal: Floating point exception (8)
[strallc:1888761] Signal code: Invalid floating point operation (7)
[strallc:1888761] Failing at address: 0x7f7c20548120
[strallc:1888761] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7c7e842520]
[strallc:1888761] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7c20548120]
[strallc:1888761] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7c204c8c1a]
[strallc:1888761] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7c205683e3]
[strallc:1888761] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7c20264a13]
[strallc:1888761] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7c20320ce5]
[strallc:1888761] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7c6e2b52c3]
[strallc:1888761] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7c6e2be7f9]
[strallc:1888761] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7c6e25f628]
[strallc:1888761] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7c6e262c2d]
[strallc:1888761] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7c6e262ea9]
[strallc:1888761] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7c83d96d23]
[strallc:1888761] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7c84129b0f]
[strallc:1888761] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7c841393e5]
[strallc:1888761] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7caaf7535d]
[strallc:1888761] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7caaf75585]
[strallc:1888761] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55ccb10e780e]
[strallc:1888761] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7c89fc425b]
[strallc:1888761] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7c89fca223]
[strallc:1888761] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7c89fcc133]
[strallc:1888761] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7c89fcccf7]
[strallc:1888761] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55ccb10d5a6f]
[strallc:1888761] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7c7e829d90]
[strallc:1888761] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7c7e829e40]
[strallc:1888761] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55ccb10d5c75]
[strallc:1888761] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 21 07:07 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElectrostaticsUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.88e-06)

Running unit tests ...

[strallc:1888773] *** Process received signal ***
[strallc:1888773] Signal: Floating point exception (8)
[strallc:1888773] Signal code: Invalid floating point operation (7)
[strallc:1888773] Failing at address: 0x7fd21d948120
[strallc:1888773] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd285842520]
[strallc:1888773] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd21d948120]
[strallc:1888773] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd21d8c8c1a]
[strallc:1888773] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd21d9683e3]
[strallc:1888773] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd21d664a13]
[strallc:1888773] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd21d720ce5]
[strallc:1888773] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd26f4b52c3]
[strallc:1888773] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd26f4be7f9]
[strallc:1888773] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd26f45f628]
[strallc:1888773] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd26f462c2d]
[strallc:1888773] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd26f462ea9]
[strallc:1888773] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd285f96d23]
[strallc:1888773] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd286390b0f]
[strallc:1888773] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd2863a03e5]
[strallc:1888773] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd2a7ee235d]
[strallc:1888773] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd2a7ee2585]
[strallc:1888773] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5582d5dd2b78]
[strallc:1888773] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd2a7e8525b]
[strallc:1888773] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd2a7e8b223]
[strallc:1888773] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd2a7e8d133]
[strallc:1888773] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd2a7e8dcf7]
[strallc:1888773] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5582d5dcccaf]
[strallc:1888773] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd285829d90]
[strallc:1888773] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd285829e40]
[strallc:1888773] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5582d5dcceb5]
[strallc:1888773] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 21 07:07 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElectroelasticUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.18e-06)

Running unit tests ...

[strallc:1888785] *** Process received signal ***
[strallc:1888785] Signal: Floating point exception (8)
[strallc:1888785] Signal code: Invalid floating point operation (7)
[strallc:1888785] Failing at address: 0x7fcf81548120
[strallc:1888785] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcfe9442520]
[strallc:1888785] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcf81548120]
[strallc:1888785] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcf814c8c1a]
[strallc:1888785] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcf815683e3]
[strallc:1888785] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcf81264a13]
[strallc:1888785] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcf81320ce5]
[strallc:1888785] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcfd30b52c3]
[strallc:1888785] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcfd30be7f9]
[strallc:1888785] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcfd305f628]
[strallc:1888785] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcfd3062c2d]
[strallc:1888785] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcfd3062ea9]
[strallc:1888785] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcfe9b96d23]
[strallc:1888785] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcfe9f90b0f]
[strallc:1888785] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcfe9fa03e5]
[strallc:1888785] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd00bb2f35d]
[strallc:1888785] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd00bb2f585]
[strallc:1888785] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55cfdb42d960]
[strallc:1888785] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd00bad225b]
[strallc:1888785] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd00bad8223]
[strallc:1888785] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd00bada133]
[strallc:1888785] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd00badacf7]
[strallc:1888785] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55cfdb42a8ff]
[strallc:1888785] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcfe9429d90]
[strallc:1888785] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcfe9429e40]
[strallc:1888785] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55cfdb42ab05]
[strallc:1888785] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 21 07:07 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

[strallc:1888797] *** Process received signal ***
[strallc:1888797] Signal: Floating point exception (8)
[strallc:1888797] Signal code: Invalid floating point operation (7)
[strallc:1888797] Failing at address: 0x7fcf7f148120
[strallc:1888797] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcfe7042520]
[strallc:1888797] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcf7f148120]
[strallc:1888797] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcf7f0c8c1a]
[strallc:1888797] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcf7f1683e3]
[strallc:1888797] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcf7ee64a13]
[strallc:1888797] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcf7ef20ce5]
[strallc:1888797] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcfd0cb52c3]
[strallc:1888797] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcfd0cbe7f9]
[strallc:1888797] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcfd0c5f628]
[strallc:1888797] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcfd0c62c2d]
[strallc:1888797] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcfd0c62ea9]
[strallc:1888797] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcfe8705d23]
[strallc:1888797] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcfe7b90b0f]
[strallc:1888797] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcfe7ba03e5]
[strallc:1888797] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fd0097c7605]
[strallc:1888797] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x561ed2f2f7c3]
[strallc:1888797] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcfe87c425b]
[strallc:1888797] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcfe87ca223]
[strallc:1888797] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcfe87cc133]
[strallc:1888797] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcfe87cccf7]
[strallc:1888797] [20] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x561ed2f2c4cf]
[strallc:1888797] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcfe7029d90]
[strallc:1888797] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcfe7029e40]
[strallc:1888797] [23] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x561ed2f2c6d5]
[strallc:1888797] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 21 07:07 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.16e-06)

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
             time for copying A into supernodes:                0.000063 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000109 s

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
[Passed] (0.000972 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000316 sec)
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
             total time spent:                                  0.000042 s

TachoSolver: Release
====================
[Passed] (0.000525 sec)
[strallc:1888809] *** Process received signal ***
[strallc:1888809] Signal: Floating point exception (8)
[strallc:1888809] Signal code: Invalid floating point operation (7)
[strallc:1888809] Failing at address: 0x7efc38b48120
[strallc:1888809] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efc9e242520]
[strallc:1888809] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efc38b48120]
[strallc:1888809] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efc38ac8c1a]
[strallc:1888809] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efc38b683e3]
[strallc:1888809] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efc38864a13]
[strallc:1888809] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efc38920ce5]
[strallc:1888809] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efc5fcb52c3]
[strallc:1888809] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efc5fcbe7f9]
[strallc:1888809] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efc5fc5f628]
[strallc:1888809] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efc5fc62c2d]
[strallc:1888809] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7efc5fc62ea9]
[strallc:1888809] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7efca204dd23]
[strallc:1888809] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efc9ed90b0f]
[strallc:1888809] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efc9eda03e5]
[strallc:1888809] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7efcc35d635d]
[strallc:1888809] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efcc35d6585]
[strallc:1888809] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55b51ec1c0f6]
[strallc:1888809] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efca213125b]
[strallc:1888809] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efca2137223]
[strallc:1888809] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efca2139133]
[strallc:1888809] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efca2139cf7]
[strallc:1888809] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55b51ec01adf]
[strallc:1888809] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efc9e229d90]
[strallc:1888809] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efc9e229e40]
[strallc:1888809] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55b51ec01ce5]
[strallc:1888809] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 21 07:07 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.32e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000167 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000121 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000178 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000176 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.00016 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000126 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.00012 sec)
[strallc:1888821] *** Process received signal ***
[strallc:1888821] Signal: Floating point exception (8)
[strallc:1888821] Signal code: Invalid floating point operation (7)
[strallc:1888821] Failing at address: 0x7f790fb48120
[strallc:1888821] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f796de42520]
[strallc:1888821] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f790fb48120]
[strallc:1888821] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f790fac8c1a]
[strallc:1888821] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f790fb683e3]
[strallc:1888821] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f790f864a13]
[strallc:1888821] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f790f920ce5]
[strallc:1888821] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f795d8b52c3]
[strallc:1888821] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f795d8be7f9]
[strallc:1888821] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f795d85f628]
[strallc:1888821] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f795d862c2d]
[strallc:1888821] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f795d862ea9]
[strallc:1888821] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f796f196d23]
[strallc:1888821] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7973349b0f]
[strallc:1888821] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f79733593e5]
[strallc:1888821] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f799a4de35d]
[strallc:1888821] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f799a4de585]
[strallc:1888821] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5586432a4e09]
[strallc:1888821] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f799a48125b]
[strallc:1888821] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f799a487223]
[strallc:1888821] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f799a489133]
[strallc:1888821] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f799a489cf7]
[strallc:1888821] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x558643299e1f]
[strallc:1888821] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f796de29d90]
[strallc:1888821] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f796de29e40]
[strallc:1888821] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55864329a025]
[strallc:1888821] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 21 07:07 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

[strallc:1888833] *** Process received signal ***
[strallc:1888833] Signal: Floating point exception (8)
[strallc:1888833] Signal code: Invalid floating point operation (7)
[strallc:1888833] Failing at address: 0x7f8293548120
[strallc:1888833] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f82f1842520]
[strallc:1888833] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8293548120]
[strallc:1888833] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f82934c8c1a]
[strallc:1888833] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f82935683e3]
[strallc:1888833] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8293264a13]
[strallc:1888833] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8293320ce5]
[strallc:1888833] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f82e12b52c3]
[strallc:1888833] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f82e12be7f9]
[strallc:1888833] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f82e125f628]
[strallc:1888833] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f82e1262c2d]
[strallc:1888833] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f82e1262ea9]
[strallc:1888833] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f82f6d96d23]
[strallc:1888833] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f82f7129b0f]
[strallc:1888833] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f82f71393e5]
[strallc:1888833] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f831dff835d]
[strallc:1888833] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f831dff8585]
[strallc:1888833] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x555e68807e95]
[strallc:1888833] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f82fcfc425b]
[strallc:1888833] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f82fcfca223]
[strallc:1888833] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f82fcfcc133]
[strallc:1888833] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f82fcfcccf7]
[strallc:1888833] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x555e687fdfef]
[strallc:1888833] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f82f1829d90]
[strallc:1888833] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f82f1829e40]
[strallc:1888833] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x555e687fe1f5]
[strallc:1888833] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 21 07:07 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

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
             time for copying A into supernodes:                0.000072 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000127 s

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
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.693 sec)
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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000018 s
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
             time for numeric factorization:                    0.000082 s
             total time spent:                                  0.000101 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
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
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000041 s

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
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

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
             time for copying A into supernodes:                0.000031 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000068 s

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
             time for copying A into supernodes:                0.000023 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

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
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000107 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000064 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000032 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000080 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000050 s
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
[Passed] (0.269 sec)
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
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000027 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000016 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000051 s

TachoSolver: Release
====================
[Passed] (0.037 sec)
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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000026 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000027 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000021 s
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.0323 sec)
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
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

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
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000074 s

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
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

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
             time for copying A into supernodes:                0.000039 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000061 s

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
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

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

Total Time: 1.3 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.48 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 21 07:07 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.19e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000148 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.54e-05 sec)
[strallc:1888857] *** Process received signal ***
[strallc:1888857] Signal: Floating point exception (8)
[strallc:1888857] Signal code: Invalid floating point operation (7)
[strallc:1888857] Failing at address: 0x7ffa6c348120
[strallc:1888857] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffad4242520]
[strallc:1888857] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffa6c348120]
[strallc:1888857] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffa6c2c8c1a]
[strallc:1888857] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffa6c3683e3]
[strallc:1888857] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffa6c064a13]
[strallc:1888857] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffa6c120ce5]
[strallc:1888857] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffabdeb52c3]
[strallc:1888857] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffabdebe7f9]
[strallc:1888857] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffabde5f628]
[strallc:1888857] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffabde62c2d]
[strallc:1888857] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffabde62ea9]
[strallc:1888857] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffad4996d23]
[strallc:1888857] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffad4d70b0f]
[strallc:1888857] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffad4d803e5]
[strallc:1888857] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ffaf68c535d]
[strallc:1888857] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffaf68c5585]
[strallc:1888857] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55d3472d3e0b]
[strallc:1888857] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffaf686825b]
[strallc:1888857] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffaf686e223]
[strallc:1888857] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffaf6870133]
[strallc:1888857] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffaf6870cf7]
[strallc:1888857] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55d3472bd2cf]
[strallc:1888857] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffad4229d90]
[strallc:1888857] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffad4229e40]
[strallc:1888857] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55d3472bd4d5]
[strallc:1888857] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 21 07:07 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.96e-06)

Running unit tests ...

[strallc:1888869] *** Process received signal ***
[strallc:1888869] Signal: Floating point exception (8)
[strallc:1888869] Signal code: Invalid floating point operation (7)
[strallc:1888869] Failing at address: 0x7f493e348120
[strallc:1888869] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f49a6242520]
[strallc:1888869] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f493e348120]
[strallc:1888869] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f493e2c8c1a]
[strallc:1888869] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f493e3683e3]
[strallc:1888869] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f493e064a13]
[strallc:1888869] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f493e120ce5]
[strallc:1888869] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4965eb52c3]
[strallc:1888869] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4965ebe7f9]
[strallc:1888869] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4965e5f628]
[strallc:1888869] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4965e62c2d]
[strallc:1888869] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4965e62ea9]
[strallc:1888869] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f49a68cbd23]
[strallc:1888869] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f49a6949b0f]
[strallc:1888869] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f49a69593e5]
[strallc:1888869] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f49c882c35d]
[strallc:1888869] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f49c882c585]
[strallc:1888869] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55db5bcf7d01]
[strallc:1888869] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f49a75c425b]
[strallc:1888869] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f49a75ca223]
[strallc:1888869] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f49a75cc133]
[strallc:1888869] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f49a75cccf7]
[strallc:1888869] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55db5bcd497f]
[strallc:1888869] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f49a6229d90]
[strallc:1888869] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f49a6229e40]
[strallc:1888869] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55db5bcd4b85]
[strallc:1888869] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 21 07:07 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.23e-06)

Running unit tests ...

[strallc:1888881] *** Process received signal ***
[strallc:1888881] Signal: Floating point exception (8)
[strallc:1888881] Signal code: Invalid floating point operation (7)
[strallc:1888881] Failing at address: 0x7f143c748120
[strallc:1888881] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f149aa42520]
[strallc:1888881] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f143c748120]
[strallc:1888881] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f143c6c8c1a]
[strallc:1888881] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f143c7683e3]
[strallc:1888881] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f143c464a13]
[strallc:1888881] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-iqbnhmvfv3u7wes2htt2m4fevyhudsrk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f143c520ce5]
[strallc:1888881] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f148a4b52c3]
[strallc:1888881] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f148a4be7f9]
[strallc:1888881] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f148a45f628]
[strallc:1888881] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f148a462c2d]
[strallc:1888881] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-rc2jjtngzsigmyrot5ycy3fci4vzk3wi/lib/libnetcdf.so.19(nc__create+0x19)[0x7f148a462ea9]
[strallc:1888881] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f14a02cbd23]
[strallc:1888881] [12] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f14a0349b0f]
[strallc:1888881] [13] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f14a03593e5]
[strallc:1888881] [14] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f14c71ac35d]
[strallc:1888881] [15] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f14c71ac585]
[strallc:1888881] [16] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5591333caad3]
[strallc:1888881] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f14a61c425b]
[strallc:1888881] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f14a61ca223]
[strallc:1888881] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f14a61cc133]
[strallc:1888881] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-dql7gzkzclejhh5shcwq2xlcve2bo5hu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f14a61cccf7]
[strallc:1888881] [21] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5591333b91ff]
[strallc:1888881] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f149aa29d90]
[strallc:1888881] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f149aa29e40]
[strallc:1888881] [24] /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5591333b9405]
[strallc:1888881] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 21 07:07 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runTachoSolverUnitTests" start time: Dec 21 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.5e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.5142e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.157e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000090 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000145 s

ExternalInterface:: factorize time 0.000172382
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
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
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000392308
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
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
             time for numeric solve:                            0.000013 s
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

tacho:: solve time (10) = 0.000335538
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

ExternalInterface:: analyze time 4.9152e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.212e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000050 s

ExternalInterface:: factorize time 6.3947e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000041 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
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
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000380157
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

tacho:: solve time (10) = 0.000349512
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00236 sec)

Total Time: 0.00245 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 21 07:08 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-g4dq5m7xszxpm2y7rsbjft6nmeetz2ps/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests
"runMeshMapUnitTests" start time: Dec 21 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.74e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0118 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0075 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00461 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00224 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00645 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000162 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.000103 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.0062 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0061 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00569 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00298 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00674 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.0063 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00345 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00666 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.212 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.11 sec)

Total Time: 8.43 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.57 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 21 07:08 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-fynwhxf/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 21 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.6e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000111 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (5.1e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.4e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)

Total Time: 0.000627 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 21 07:08 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 21 07:08 MST
