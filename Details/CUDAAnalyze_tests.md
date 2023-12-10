Start testing: Dec 09 17:34 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.66e-06)

Running unit tests ...

[strallc:1465474] *** Process received signal ***
[strallc:1465474] Signal: Floating point exception (8)
[strallc:1465474] Signal code: Invalid floating point operation (7)
[strallc:1465474] Failing at address: 0x7fa10e548120
[strallc:1465474] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa176442520]
[strallc:1465474] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa10e548120]
[strallc:1465474] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa10e4c8c1a]
[strallc:1465474] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa10e5683e3]
[strallc:1465474] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa10e264a13]
[strallc:1465474] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa10e320ce5]
[strallc:1465474] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa1600b52c3]
[strallc:1465474] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa1600be7f9]
[strallc:1465474] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa16005f628]
[strallc:1465474] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa160062c2d]
[strallc:1465474] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa160062ea9]
[strallc:1465474] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa177b05d23]
[strallc:1465474] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa176f90b0f]
[strallc:1465474] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa176fa03e5]
[strallc:1465474] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa198be335d]
[strallc:1465474] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa198be3585]
[strallc:1465474] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_3390c884_145738018createSquareMatrixEv+0xfa)[0x5570d614294a]
[strallc:1465474] [17] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5570d61441bd]
[strallc:1465474] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa177bc425b]
[strallc:1465474] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa177bca223]
[strallc:1465474] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa177bcc133]
[strallc:1465474] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa177bcccf7]
[strallc:1465474] [22] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5570d610e35f]
[strallc:1465474] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa176429d90]
[strallc:1465474] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa176429e40]
[strallc:1465474] [25] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5570d610e565]
[strallc:1465474] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 09 17:34 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runBLASUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.23e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000202 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.93e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.661 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.83e-05 sec)
[strallc:1465486] *** Process received signal ***
[strallc:1465486] Signal: Floating point exception (8)
[strallc:1465486] Signal code: Invalid floating point operation (7)
[strallc:1465486] Failing at address: 0x7fe365548120
[strallc:1465486] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe3e5242520]
[strallc:1465486] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe365548120]
[strallc:1465486] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe3654c8c1a]
[strallc:1465486] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe3655683e3]
[strallc:1465486] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe365264a13]
[strallc:1465486] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe365320ce5]
[strallc:1465486] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe367cb52c3]
[strallc:1465486] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe367cbe7f9]
[strallc:1465486] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe367c5f628]
[strallc:1465486] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe367c62c2d]
[strallc:1465486] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe367c62ea9]
[strallc:1465486] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe3e5870d23]
[strallc:1465486] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe3e5d90b0f]
[strallc:1465486] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe3e5da03e5]
[strallc:1465486] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe3f02db35d]
[strallc:1465486] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe3f02db585]
[strallc:1465486] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56464d915da8]
[strallc:1465486] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe3ea5c425b]
[strallc:1465486] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe3ea5ca223]
[strallc:1465486] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe3ea5cc133]
[strallc:1465486] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe3ea5cccf7]
[strallc:1465486] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests(main+0x4f)[0x56464d91408f]
[strallc:1465486] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe3e5229d90]
[strallc:1465486] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe3e5229e40]
[strallc:1465486] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BLASUnitTests(_start+0x25)[0x56464d914295]
[strallc:1465486] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 09 17:34 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElectroThermalUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.86e-06)

Running unit tests ...

[strallc:1465498] *** Process received signal ***
[strallc:1465498] Signal: Floating point exception (8)
[strallc:1465498] Signal code: Invalid floating point operation (7)
[strallc:1465498] Failing at address: 0x7fe5e5f48120
[strallc:1465498] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe64de42520]
[strallc:1465498] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe5e5f48120]
[strallc:1465498] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe5e5ec8c1a]
[strallc:1465498] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe5e5f683e3]
[strallc:1465498] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe5e5c64a13]
[strallc:1465498] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe5e5d20ce5]
[strallc:1465498] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe637ab52c3]
[strallc:1465498] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe637abe7f9]
[strallc:1465498] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe637a5f628]
[strallc:1465498] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe637a62c2d]
[strallc:1465498] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe637a62ea9]
[strallc:1465498] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe64e9ddd23]
[strallc:1465498] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe64f149b0f]
[strallc:1465498] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe64f1593e5]
[strallc:1465498] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe6705f835d]
[strallc:1465498] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe6705f8585]
[strallc:1465498] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5582a2ae70a2]
[strallc:1465498] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe67046825b]
[strallc:1465498] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe67046e223]
[strallc:1465498] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe670470133]
[strallc:1465498] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe670470cf7]
[strallc:1465498] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5582a2adf2ef]
[strallc:1465498] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe64de29d90]
[strallc:1465498] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe64de29e40]
[strallc:1465498] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5582a2adf4f5]
[strallc:1465498] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 09 17:34 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000304 sec)
[strallc:1465510] *** Process received signal ***
[strallc:1465510] Signal: Floating point exception (8)
[strallc:1465510] Signal code: Invalid floating point operation (7)
[strallc:1465510] Failing at address: 0x7fa046548120
[strallc:1465510] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa0ae442520]
[strallc:1465510] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa046548120]
[strallc:1465510] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa0464c8c1a]
[strallc:1465510] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa0465683e3]
[strallc:1465510] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa046264a13]
[strallc:1465510] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa046320ce5]
[strallc:1465510] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa0980b52c3]
[strallc:1465510] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa0980be7f9]
[strallc:1465510] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa09805f628]
[strallc:1465510] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa098062c2d]
[strallc:1465510] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa098062ea9]
[strallc:1465510] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa0afad8d23]
[strallc:1465510] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa0aef90b0f]
[strallc:1465510] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa0aefa03e5]
[strallc:1465510] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa0d0b7a35d]
[strallc:1465510] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa0d0b7a585]
[strallc:1465510] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557d77d7f408]
[strallc:1465510] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa0afbc425b]
[strallc:1465510] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa0afbca223]
[strallc:1465510] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa0afbcc133]
[strallc:1465510] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa0afbcccf7]
[strallc:1465510] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x557d77d768ff]
[strallc:1465510] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa0ae429d90]
[strallc:1465510] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa0ae429e40]
[strallc:1465510] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x557d77d76b05]
[strallc:1465510] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 09 17:34 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000149 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.00011 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.83e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.82e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.41e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.26e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.28e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.33e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.71e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.25e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.04e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000116 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.11e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.42e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.37e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)

Total Time: 0.0015 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 09 17:34 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.36e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00038 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.86e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000252 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00102 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000164 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00098 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000118 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000442 sec)

Total Time: 0.0036 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 09 17:34 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runMaterialBasisUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.72e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000226 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.54e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000159 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000119 sec)

Total Time: 0.000646 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 09 17:34 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runReadDataUnitTests" start time: Dec 09 17:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.29e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.4e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.27e-05 sec)
[strallc:1465558] *** Process received signal ***
[strallc:1465558] Signal: Floating point exception (8)
[strallc:1465558] Signal code: Invalid floating point operation (7)
[strallc:1465558] Failing at address: 0x7fdd71b48120
[strallc:1465558] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fddd9a42520]
[strallc:1465558] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdd71b48120]
[strallc:1465558] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdd71ac8c1a]
[strallc:1465558] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdd71b683e3]
[strallc:1465558] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdd71864a13]
[strallc:1465558] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdd71920ce5]
[strallc:1465558] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fddc36b52c3]
[strallc:1465558] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fddc36be7f9]
[strallc:1465558] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fddc365f628]
[strallc:1465558] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fddc3662c2d]
[strallc:1465558] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fddc3662ea9]
[strallc:1465558] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fddda5ddd23]
[strallc:1465558] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdddad49b0f]
[strallc:1465558] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdddad593e5]
[strallc:1465558] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fddfc10f35d]
[strallc:1465558] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fddfc10f585]
[strallc:1465558] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x559f3512c3c7]
[strallc:1465558] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fddfc0b225b]
[strallc:1465558] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fddfc0b8223]
[strallc:1465558] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fddfc0ba133]
[strallc:1465558] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fddfc0bacf7]
[strallc:1465558] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests(main+0x4f)[0x559f35126eef]
[strallc:1465558] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fddd9a29d90]
[strallc:1465558] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fddd9a29e40]
[strallc:1465558] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ReadDataUnitTests(_start+0x25)[0x559f351270f5]
[strallc:1465558] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 09 17:35 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

[strallc:1465571] *** Process received signal ***
[strallc:1465571] Signal: Floating point exception (8)
[strallc:1465571] Signal code: Invalid floating point operation (7)
[strallc:1465571] Failing at address: 0x7f48cf348120
[strallc:1465571] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4937242520]
[strallc:1465571] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f48cf348120]
[strallc:1465571] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f48cf2c8c1a]
[strallc:1465571] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f48cf3683e3]
[strallc:1465571] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f48cf064a13]
[strallc:1465571] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f48cf120ce5]
[strallc:1465571] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4920eb52c3]
[strallc:1465571] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4920ebe7f9]
[strallc:1465571] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4920e5f628]
[strallc:1465571] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4920e62c2d]
[strallc:1465571] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4920e62ea9]
[strallc:1465571] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4937996d23]
[strallc:1465571] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4937d90b0f]
[strallc:1465571] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4937da03e5]
[strallc:1465571] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f49598f535d]
[strallc:1465571] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f49598f5585]
[strallc:1465571] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55e996c14e74]
[strallc:1465571] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f495989825b]
[strallc:1465571] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f495989e223]
[strallc:1465571] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f49598a0133]
[strallc:1465571] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f49598a0cf7]
[strallc:1465571] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55e996c10eef]
[strallc:1465571] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4937229d90]
[strallc:1465571] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4937229e40]
[strallc:1465571] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55e996c110f5]
[strallc:1465571] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 09 17:35 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElementUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.05e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.03e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.47e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000117 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (6.04e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.31e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.06e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.41e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.29e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.34e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.11e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.04e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (9.42e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.5e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000206 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.00018 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.31e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.7e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.93e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.89e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.7e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000137 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.98e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (7.15e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.29e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.04e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (4.21e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.72e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.96e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.25e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.77e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (4.3e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.62e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.19e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.46e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.82e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.11e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.49e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.61e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.13e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.56e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.75e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.48e-05 sec)
[strallc:1465583] *** Process received signal ***
[strallc:1465583] Signal: Floating point exception (8)
[strallc:1465583] Signal code: Invalid floating point operation (7)
[strallc:1465583] Failing at address: 0x7ff881148120
[strallc:1465583] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff90a642520]
[strallc:1465583] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff881148120]
[strallc:1465583] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff8810c8c1a]
[strallc:1465583] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff8811683e3]
[strallc:1465583] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff880e64a13]
[strallc:1465583] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff880f20ce5]
[strallc:1465583] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff8a88b52c3]
[strallc:1465583] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff8a88be7f9]
[strallc:1465583] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff8a885f628]
[strallc:1465583] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff8a8862c2d]
[strallc:1465583] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff8a8862ea9]
[strallc:1465583] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff90a492d23]
[strallc:1465583] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff90ac62b0f]
[strallc:1465583] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff90ac723e5]
[strallc:1465583] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff90b7fa35d]
[strallc:1465583] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff90b7fa585]
[strallc:1465583] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x559aecf33cb1]
[strallc:1465583] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff90b3c225b]
[strallc:1465583] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff90b3c8223]
[strallc:1465583] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff90b3ca133]
[strallc:1465583] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff90b3cacf7]
[strallc:1465583] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests(main+0x4f)[0x559aecef898f]
[strallc:1465583] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff90a629d90]
[strallc:1465583] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff90a629e40]
[strallc:1465583] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElementUnitTests(_start+0x25)[0x559aecef8b95]
[strallc:1465583] *** End of error message ***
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
"runElementUnitTests" end time: Dec 09 17:35 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000258 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.7e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.89e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.74e-06 sec)

Total Time: 0.000425 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 09 17:35 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runTensorNormUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.79e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000343 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000177 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000162 sec)

Total Time: 0.000787 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 09 17:35 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.77e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.65e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.49e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.5e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.92e-05 sec)

Total Time: 0.000294 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 09 17:35 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runThermostaticUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000162 sec)
[strallc:1465631] *** Process received signal ***
[strallc:1465631] Signal: Floating point exception (8)
[strallc:1465631] Signal code: Invalid floating point operation (7)
[strallc:1465631] Failing at address: 0x7f5e2b748120
[strallc:1465631] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5e93642520]
[strallc:1465631] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5e2b748120]
[strallc:1465631] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5e2b6c8c1a]
[strallc:1465631] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5e2b7683e3]
[strallc:1465631] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5e2b464a13]
[strallc:1465631] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5e2b520ce5]
[strallc:1465631] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5e532b52c3]
[strallc:1465631] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5e532be7f9]
[strallc:1465631] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5e5325f628]
[strallc:1465631] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5e53262c2d]
[strallc:1465631] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5e53262ea9]
[strallc:1465631] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5e93ccbd23]
[strallc:1465631] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5e93d49b0f]
[strallc:1465631] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5e93d593e5]
[strallc:1465631] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5eb5c3435d]
[strallc:1465631] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5eb5c34585]
[strallc:1465631] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5616571774f8]
[strallc:1465631] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5e949c425b]
[strallc:1465631] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5e949ca223]
[strallc:1465631] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5e949cc133]
[strallc:1465631] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5e949cccf7]
[strallc:1465631] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests(main+0x4f)[0x56165716596f]
[strallc:1465631] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5e93629d90]
[strallc:1465631] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5e93629e40]
[strallc:1465631] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermostaticUnitTests(_start+0x25)[0x561657165b75]
[strallc:1465631] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 09 17:35 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElastostaticUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.25e-06)

Running unit tests ...

[strallc:1465643] *** Process received signal ***
[strallc:1465643] Signal: Floating point exception (8)
[strallc:1465643] Signal code: Invalid floating point operation (7)
[strallc:1465643] Failing at address: 0x7f4c72b48120
[strallc:1465643] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4cdaa42520]
[strallc:1465643] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4c72b48120]
[strallc:1465643] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4c72ac8c1a]
[strallc:1465643] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4c72b683e3]
[strallc:1465643] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4c72864a13]
[strallc:1465643] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4c72920ce5]
[strallc:1465643] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4cc46b52c3]
[strallc:1465643] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4cc46be7f9]
[strallc:1465643] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4cc465f628]
[strallc:1465643] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4cc4662c2d]
[strallc:1465643] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4cc4662ea9]
[strallc:1465643] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4cdb196d23]
[strallc:1465643] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4cdb590b0f]
[strallc:1465643] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4cdb5a03e5]
[strallc:1465643] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4cfd0ef35d]
[strallc:1465643] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4cfd0ef585]
[strallc:1465643] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55e3eb1dd1f3]
[strallc:1465643] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4cfd09225b]
[strallc:1465643] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4cfd098223]
[strallc:1465643] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4cfd09a133]
[strallc:1465643] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4cfd09acf7]
[strallc:1465643] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55e3eb1cb13f]
[strallc:1465643] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4cdaa29d90]
[strallc:1465643] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4cdaa29e40]
[strallc:1465643] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55e3eb1cb345]
[strallc:1465643] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 09 17:35 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:1465655] *** Process received signal ***
[strallc:1465655] Signal: Floating point exception (8)
[strallc:1465655] Signal code: Invalid floating point operation (7)
[strallc:1465655] Failing at address: 0x7fb57c948120
[strallc:1465655] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb5e4842520]
[strallc:1465655] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb57c948120]
[strallc:1465655] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb57c8c8c1a]
[strallc:1465655] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb57c9683e3]
[strallc:1465655] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb57c664a13]
[strallc:1465655] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb57c720ce5]
[strallc:1465655] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb5ce4b52c3]
[strallc:1465655] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb5ce4be7f9]
[strallc:1465655] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb5ce45f628]
[strallc:1465655] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb5ce462c2d]
[strallc:1465655] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb5ce462ea9]
[strallc:1465655] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb5e4f96d23]
[strallc:1465655] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb5e5390b0f]
[strallc:1465655] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb5e53a03e5]
[strallc:1465655] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb606f1f35d]
[strallc:1465655] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb606f1f585]
[strallc:1465655] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55c2fa62c863]
[strallc:1465655] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb606ec225b]
[strallc:1465655] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb606ec8223]
[strallc:1465655] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb606eca133]
[strallc:1465655] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb606ecacf7]
[strallc:1465655] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55c2fa618d5f]
[strallc:1465655] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb5e4829d90]
[strallc:1465655] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb5e4829e40]
[strallc:1465655] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55c2fa618f65]
[strallc:1465655] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 09 17:35 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runThermoelasticUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:1465667] *** Process received signal ***
[strallc:1465667] Signal: Floating point exception (8)
[strallc:1465667] Signal code: Invalid floating point operation (7)
[strallc:1465667] Failing at address: 0x7fe51db48120
[strallc:1465667] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe585a42520]
[strallc:1465667] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe51db48120]
[strallc:1465667] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe51dac8c1a]
[strallc:1465667] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe51db683e3]
[strallc:1465667] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe51d864a13]
[strallc:1465667] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe51d920ce5]
[strallc:1465667] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe5456b52c3]
[strallc:1465667] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe5456be7f9]
[strallc:1465667] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe54565f628]
[strallc:1465667] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe545662c2d]
[strallc:1465667] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe545662ea9]
[strallc:1465667] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe5860cbd23]
[strallc:1465667] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe586149b0f]
[strallc:1465667] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe5861593e5]
[strallc:1465667] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fe5a8032605]
[strallc:1465667] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55ba49d9b9e4]
[strallc:1465667] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe586dc425b]
[strallc:1465667] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe586dca223]
[strallc:1465667] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe586dcc133]
[strallc:1465667] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe586dcccf7]
[strallc:1465667] [20] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55ba49d9737f]
[strallc:1465667] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe585a29d90]
[strallc:1465667] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe585a29e40]
[strallc:1465667] [23] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55ba49d97585]
[strallc:1465667] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 09 17:35 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runAugLagStressUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.32e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000154 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (0.000104 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.95e-05 sec)
[strallc:1465679] *** Process received signal ***
[strallc:1465679] Signal: Floating point exception (8)
[strallc:1465679] Signal code: Invalid floating point operation (7)
[strallc:1465679] Failing at address: 0x7f051ff48120
[strallc:1465679] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f057e242520]
[strallc:1465679] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f051ff48120]
[strallc:1465679] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f051fec8c1a]
[strallc:1465679] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f051ff683e3]
[strallc:1465679] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f051fc64a13]
[strallc:1465679] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f051fd20ce5]
[strallc:1465679] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f056dcb52c3]
[strallc:1465679] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f056dcbe7f9]
[strallc:1465679] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f056dc5f628]
[strallc:1465679] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f056dc62c2d]
[strallc:1465679] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f056dc62ea9]
[strallc:1465679] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f057f596d23]
[strallc:1465679] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0583749b0f]
[strallc:1465679] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f05837593e5]
[strallc:1465679] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f05aa90f35d]
[strallc:1465679] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f05aa90f585]
[strallc:1465679] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55641699780e]
[strallc:1465679] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f05aa8b225b]
[strallc:1465679] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f05aa8b8223]
[strallc:1465679] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f05aa8ba133]
[strallc:1465679] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f05aa8bacf7]
[strallc:1465679] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests(main+0x4f)[0x556416985a6f]
[strallc:1465679] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f057e229d90]
[strallc:1465679] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f057e229e40]
[strallc:1465679] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressUnitTests(_start+0x25)[0x556416985c75]
[strallc:1465679] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 09 17:35 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElectrostaticsUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.09e-06)

Running unit tests ...

[strallc:1465691] *** Process received signal ***
[strallc:1465691] Signal: Floating point exception (8)
[strallc:1465691] Signal code: Invalid floating point operation (7)
[strallc:1465691] Failing at address: 0x7fe784f48120
[strallc:1465691] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe7ece42520]
[strallc:1465691] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe784f48120]
[strallc:1465691] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe784ec8c1a]
[strallc:1465691] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe784f683e3]
[strallc:1465691] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe784c64a13]
[strallc:1465691] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe784d20ce5]
[strallc:1465691] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe7d6ab52c3]
[strallc:1465691] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe7d6abe7f9]
[strallc:1465691] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe7d6a5f628]
[strallc:1465691] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe7d6a62c2d]
[strallc:1465691] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe7d6a62ea9]
[strallc:1465691] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe7ee505d23]
[strallc:1465691] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe7ed990b0f]
[strallc:1465691] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe7ed9a03e5]
[strallc:1465691] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe80f5d735d]
[strallc:1465691] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe80f5d7585]
[strallc:1465691] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a53bacbb78]
[strallc:1465691] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe7ee5c425b]
[strallc:1465691] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe7ee5ca223]
[strallc:1465691] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe7ee5cc133]
[strallc:1465691] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe7ee5cccf7]
[strallc:1465691] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55a53bac5caf]
[strallc:1465691] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe7ece29d90]
[strallc:1465691] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe7ece29e40]
[strallc:1465691] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55a53bac5eb5]
[strallc:1465691] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 09 17:35 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElectroelasticUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.95e-07)

Running unit tests ...

[strallc:1465703] *** Process received signal ***
[strallc:1465703] Signal: Floating point exception (8)
[strallc:1465703] Signal code: Invalid floating point operation (7)
[strallc:1465703] Failing at address: 0x7f111d948120
[strallc:1465703] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1185842520]
[strallc:1465703] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f111d948120]
[strallc:1465703] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f111d8c8c1a]
[strallc:1465703] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f111d9683e3]
[strallc:1465703] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f111d664a13]
[strallc:1465703] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f111d720ce5]
[strallc:1465703] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f116f4b52c3]
[strallc:1465703] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f116f4be7f9]
[strallc:1465703] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f116f45f628]
[strallc:1465703] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f116f462c2d]
[strallc:1465703] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f116f462ea9]
[strallc:1465703] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1186f05d23]
[strallc:1465703] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1186390b0f]
[strallc:1465703] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f11863a03e5]
[strallc:1465703] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f11a7fcc35d]
[strallc:1465703] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f11a7fcc585]
[strallc:1465703] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55918f738960]
[strallc:1465703] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1186fc425b]
[strallc:1465703] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1186fca223]
[strallc:1465703] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1186fcc133]
[strallc:1465703] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1186fcccf7]
[strallc:1465703] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55918f7358ff]
[strallc:1465703] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1185829d90]
[strallc:1465703] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1185829e40]
[strallc:1465703] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55918f735b05]
[strallc:1465703] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 09 17:35 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

[strallc:1465715] *** Process received signal ***
[strallc:1465715] Signal: Floating point exception (8)
[strallc:1465715] Signal code: Invalid floating point operation (7)
[strallc:1465715] Failing at address: 0x7f06bf548120
[strallc:1465715] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0727442520]
[strallc:1465715] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f06bf548120]
[strallc:1465715] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f06bf4c8c1a]
[strallc:1465715] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f06bf5683e3]
[strallc:1465715] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f06bf264a13]
[strallc:1465715] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f06bf320ce5]
[strallc:1465715] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f07110b52c3]
[strallc:1465715] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f07110be7f9]
[strallc:1465715] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f071105f628]
[strallc:1465715] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0711062c2d]
[strallc:1465715] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0711062ea9]
[strallc:1465715] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0728afed23]
[strallc:1465715] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0727f90b0f]
[strallc:1465715] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0727fa03e5]
[strallc:1465715] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f0749b9c605]
[strallc:1465715] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x55b8bc4a97c3]
[strallc:1465715] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0728bc425b]
[strallc:1465715] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0728bca223]
[strallc:1465715] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0728bcc133]
[strallc:1465715] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0728bcccf7]
[strallc:1465715] [20] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55b8bc4a64cf]
[strallc:1465715] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0727429d90]
[strallc:1465715] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0727429e40]
[strallc:1465715] [23] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55b8bc4a66d5]
[strallc:1465715] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 09 17:35 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.69e-06)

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
             time for copying A into supernodes:                0.000061 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000107 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000065 s

TachoSolver: Release
====================
[Passed] (0.000978 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000317 sec)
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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.000532 sec)
[strallc:1465727] *** Process received signal ***
[strallc:1465727] Signal: Floating point exception (8)
[strallc:1465727] Signal code: Invalid floating point operation (7)
[strallc:1465727] Failing at address: 0x7f7045f48120
[strallc:1465727] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f70ab642520]
[strallc:1465727] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7045f48120]
[strallc:1465727] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7045ec8c1a]
[strallc:1465727] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7045f683e3]
[strallc:1465727] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7045c64a13]
[strallc:1465727] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7045d20ce5]
[strallc:1465727] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f706d0b52c3]
[strallc:1465727] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f706d0be7f9]
[strallc:1465727] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f706d05f628]
[strallc:1465727] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f706d062c2d]
[strallc:1465727] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f706d062ea9]
[strallc:1465727] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f70abccbd23]
[strallc:1465727] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f70abd49b0f]
[strallc:1465727] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f70abd593e5]
[strallc:1465727] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f70d094135d]
[strallc:1465727] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f70d0941585]
[strallc:1465727] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55e04e25b0f6]
[strallc:1465727] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f70ac9c425b]
[strallc:1465727] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f70ac9ca223]
[strallc:1465727] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f70ac9cc133]
[strallc:1465727] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f70ac9cccf7]
[strallc:1465727] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55e04e240adf]
[strallc:1465727] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f70ab629d90]
[strallc:1465727] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f70ab629e40]
[strallc:1465727] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55e04e240ce5]
[strallc:1465727] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 09 17:35 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.94e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000191 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000113 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000177 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.0002 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.00018 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000147 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000142 sec)
[strallc:1465739] *** Process received signal ***
[strallc:1465739] Signal: Floating point exception (8)
[strallc:1465739] Signal code: Invalid floating point operation (7)
[strallc:1465739] Failing at address: 0x7f1e41348120
[strallc:1465739] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1e9f642520]
[strallc:1465739] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1e41348120]
[strallc:1465739] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1e412c8c1a]
[strallc:1465739] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1e413683e3]
[strallc:1465739] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1e41064a13]
[strallc:1465739] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1e41120ce5]
[strallc:1465739] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1e8f0b52c3]
[strallc:1465739] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1e8f0be7f9]
[strallc:1465739] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1e8f05f628]
[strallc:1465739] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1e8f062c2d]
[strallc:1465739] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1e8f062ea9]
[strallc:1465739] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1ea4f05d23]
[strallc:1465739] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1ea0949b0f]
[strallc:1465739] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1ea09593e5]
[strallc:1465739] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1ecbc7435d]
[strallc:1465739] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1ecbc74585]
[strallc:1465739] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x556cc7da2e09]
[strallc:1465739] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1ea4fc425b]
[strallc:1465739] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1ea4fca223]
[strallc:1465739] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1ea4fcc133]
[strallc:1465739] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1ea4fcccf7]
[strallc:1465739] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x556cc7d97e1f]
[strallc:1465739] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1e9f629d90]
[strallc:1465739] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1e9f629e40]
[strallc:1465739] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x556cc7d98025]
[strallc:1465739] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 09 17:35 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.05e-06)

Running unit tests ...

[strallc:1465751] *** Process received signal ***
[strallc:1465751] Signal: Floating point exception (8)
[strallc:1465751] Signal code: Invalid floating point operation (7)
[strallc:1465751] Failing at address: 0x7f942e148120
[strallc:1465751] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f948c442520]
[strallc:1465751] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f942e148120]
[strallc:1465751] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f942e0c8c1a]
[strallc:1465751] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f942e1683e3]
[strallc:1465751] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f942de64a13]
[strallc:1465751] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f942df20ce5]
[strallc:1465751] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f947beb52c3]
[strallc:1465751] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f947bebe7f9]
[strallc:1465751] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f947be5f628]
[strallc:1465751] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f947be62c2d]
[strallc:1465751] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f947be62ea9]
[strallc:1465751] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f948d796d23]
[strallc:1465751] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9491949b0f]
[strallc:1465751] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f94919593e5]
[strallc:1465751] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f94b8b8a35d]
[strallc:1465751] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f94b8b8a585]
[strallc:1465751] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55adfc8a2e95]
[strallc:1465751] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9497b3125b]
[strallc:1465751] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9497b37223]
[strallc:1465751] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9497b39133]
[strallc:1465751] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9497b39cf7]
[strallc:1465751] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55adfc898fef]
[strallc:1465751] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f948c429d90]
[strallc:1465751] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f948c429e40]
[strallc:1465751] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55adfc8991f5]
[strallc:1465751] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 09 17:35 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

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
             time for copying A into supernodes:                0.000070 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000126 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000030 s
             time for numeric solve:                            0.000058 s
             total time spent:                                  0.000087 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000045 s

TachoSolver: Release
====================
[Passed] (0.0264 sec)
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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000080 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000041 s
             time for numeric factorization:                    0.000079 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000077 s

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000054 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000036 s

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
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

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
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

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
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000051 s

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
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000052 s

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
[Passed] (0.242 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.0321 sec)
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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000030 s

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.0268 sec)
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000023 s
             total time spent:                                  0.000035 s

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000049 s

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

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
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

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
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000070 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000028 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000119 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000070 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000111 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000070 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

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
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000028 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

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
             time for extra work e.g.,copy rhs:                 0.000028 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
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
[Passed] (0.258 sec)

Total Time: 1.28 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.50 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 09 17:35 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000141 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (0.000112 sec)
[strallc:1465776] *** Process received signal ***
[strallc:1465776] Signal: Floating point exception (8)
[strallc:1465776] Signal code: Invalid floating point operation (7)
[strallc:1465776] Failing at address: 0x7f03d8548120
[strallc:1465776] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0440442520]
[strallc:1465776] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f03d8548120]
[strallc:1465776] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f03d84c8c1a]
[strallc:1465776] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f03d85683e3]
[strallc:1465776] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f03d8264a13]
[strallc:1465776] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f03d8320ce5]
[strallc:1465776] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f042a0b52c3]
[strallc:1465776] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f042a0be7f9]
[strallc:1465776] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f042a05f628]
[strallc:1465776] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f042a062c2d]
[strallc:1465776] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f042a062ea9]
[strallc:1465776] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0440b96d23]
[strallc:1465776] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0440f90b0f]
[strallc:1465776] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0440fa03e5]
[strallc:1465776] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f0462b5635d]
[strallc:1465776] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0462b56585]
[strallc:1465776] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5555f4515e0b]
[strallc:1465776] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0462af925b]
[strallc:1465776] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0462aff223]
[strallc:1465776] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0462b01133]
[strallc:1465776] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0462b01cf7]
[strallc:1465776] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5555f44ff2cf]
[strallc:1465776] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0440429d90]
[strallc:1465776] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0440429e40]
[strallc:1465776] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5555f44ff4d5]
[strallc:1465776] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 09 17:35 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.58e-06)

Running unit tests ...

[strallc:1465788] *** Process received signal ***
[strallc:1465788] Signal: Floating point exception (8)
[strallc:1465788] Signal code: Invalid floating point operation (7)
[strallc:1465788] Failing at address: 0x7f78b7548120
[strallc:1465788] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f791f442520]
[strallc:1465788] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f78b7548120]
[strallc:1465788] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78b74c8c1a]
[strallc:1465788] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78b75683e3]
[strallc:1465788] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f78b7264a13]
[strallc:1465788] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f78b7320ce5]
[strallc:1465788] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f79090b52c3]
[strallc:1465788] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f79090be7f9]
[strallc:1465788] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f790905f628]
[strallc:1465788] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7909062c2d]
[strallc:1465788] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7909062ea9]
[strallc:1465788] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7f791fb96d23]
[strallc:1465788] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f791ff90b0f]
[strallc:1465788] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f791ffa03e5]
[strallc:1465788] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7941ad735d]
[strallc:1465788] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7941ad7585]
[strallc:1465788] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55e8bce02d01]
[strallc:1465788] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7941a7a25b]
[strallc:1465788] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7941a80223]
[strallc:1465788] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7941a82133]
[strallc:1465788] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7941a82cf7]
[strallc:1465788] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e8bcddf97f]
[strallc:1465788] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f791f429d90]
[strallc:1465788] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f791f429e40]
[strallc:1465788] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e8bcddfb85]
[strallc:1465788] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 09 17:35 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:1465800] *** Process received signal ***
[strallc:1465800] Signal: Floating point exception (8)
[strallc:1465800] Signal code: Invalid floating point operation (7)
[strallc:1465800] Failing at address: 0x7fbe66d48120
[strallc:1465800] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbec5042520]
[strallc:1465800] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbe66d48120]
[strallc:1465800] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe66cc8c1a]
[strallc:1465800] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe66d683e3]
[strallc:1465800] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe66a64a13]
[strallc:1465800] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-huibolsulncintpefhlcaylha2mjcyvx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe66b20ce5]
[strallc:1465800] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbeb4ab52c3]
[strallc:1465800] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbeb4abe7f9]
[strallc:1465800] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbeb4a5f628]
[strallc:1465800] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbeb4a62c2d]
[strallc:1465800] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2vyzqwwdt3wc5wiwpwbornauxnyjw62n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbeb4a62ea9]
[strallc:1465800] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbec6396d23]
[strallc:1465800] [12] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbeca549b0f]
[strallc:1465800] [13] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbeca5593e5]
[strallc:1465800] [14] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbef173235d]
[strallc:1465800] [15] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbef1732585]
[strallc:1465800] [16] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5555aaa8ead3]
[strallc:1465800] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbef16d525b]
[strallc:1465800] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbef16db223]
[strallc:1465800] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbef16dd133]
[strallc:1465800] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-viqtnzaj4ss6xs4ndwqwy4edhbn5bci4/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbef16ddcf7]
[strallc:1465800] [21] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5555aaa7d1ff]
[strallc:1465800] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbec5029d90]
[strallc:1465800] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbec5029e40]
[strallc:1465800] [24] /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5555aaa7d405]
[strallc:1465800] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 09 17:35 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runTachoSolverUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.21e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.4991e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.394e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000071 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000124 s

ExternalInterface:: factorize time 0.000161202
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000057 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000412206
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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000347181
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

ExternalInterface:: analyze time 4.8182e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.324e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000047 s

ExternalInterface:: factorize time 5.8627e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000043 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

tacho:: solve time (10) = 0.000385669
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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000025 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

tacho:: solve time (10) = 0.000361225
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00238 sec)

Total Time: 0.00247 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 09 17:35 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-4f5om4zkvn6mmxszwcvmf7q32nzaoha3/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests
"runMeshMapUnitTests" start time: Dec 09 17:35 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.26e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0119 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00755 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.0047 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.0023 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00657 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000168 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.000107 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00636 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00632 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00592 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00313 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00703 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00657 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00372 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00702 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.215 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.1 sec)

Total Time: 8.43 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.55 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 09 17:36 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-6oca2nz/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 09 17:36 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.5e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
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
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.9e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000109 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000621 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 09 17:36 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 09 17:36 MST
