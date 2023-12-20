Start testing: Dec 20 07:05 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 20 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

[strallc:267140] *** Process received signal ***
[strallc:267140] Signal: Floating point exception (8)
[strallc:267140] Signal code: Invalid floating point operation (7)
[strallc:267140] Failing at address: 0x7fceaf548120
[strallc:267140] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcf17442520]
[strallc:267140] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fceaf548120]
[strallc:267140] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fceaf4c8c1a]
[strallc:267140] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fceaf5683e3]
[strallc:267140] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fceaf264a13]
[strallc:267140] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fceaf320ce5]
[strallc:267140] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcf010b52c3]
[strallc:267140] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcf010be7f9]
[strallc:267140] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcf0105f628]
[strallc:267140] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcf01062c2d]
[strallc:267140] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcf01062ea9]
[strallc:267140] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcf17fddd23]
[strallc:267140] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcf18749b0f]
[strallc:267140] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcf187593e5]
[strallc:267140] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fcf39c2135d]
[strallc:267140] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcf39c21585]
[strallc:267140] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests64_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_e50ef67f_25912518createSquareMatrixEv+0xfa)[0x55a09e34394a]
[strallc:267140] [17] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55a09e3451bd]
[strallc:267140] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcf39a9125b]
[strallc:267140] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcf39a97223]
[strallc:267140] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcf39a99133]
[strallc:267140] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcf39a99cf7]
[strallc:267140] [22] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55a09e30f35f]
[strallc:267140] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcf17429d90]
[strallc:267140] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcf17429e40]
[strallc:267140] [25] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55a09e30f565]
[strallc:267140] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 20 07:05 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runBLASUnitTests" start time: Dec 20 07:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000203 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (9.11e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.662 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.34e-05 sec)
[strallc:267152] *** Process received signal ***
[strallc:267152] Signal: Floating point exception (8)
[strallc:267152] Signal code: Invalid floating point operation (7)
[strallc:267152] Failing at address: 0x7ff81e748120
[strallc:267152] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff89e442520]
[strallc:267152] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff81e748120]
[strallc:267152] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff81e6c8c1a]
[strallc:267152] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff81e7683e3]
[strallc:267152] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff81e464a13]
[strallc:267152] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff81e520ce5]
[strallc:267152] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff820eb52c3]
[strallc:267152] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff820ebe7f9]
[strallc:267152] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff820e5f628]
[strallc:267152] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff820e62c2d]
[strallc:267152] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff820e62ea9]
[strallc:267152] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff89ea70d23]
[strallc:267152] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff89ef90b0f]
[strallc:267152] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff89efa03e5]
[strallc:267152] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff8a94b135d]
[strallc:267152] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff8a94b1585]
[strallc:267152] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x556c579a0da8]
[strallc:267152] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff8a37c425b]
[strallc:267152] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff8a37ca223]
[strallc:267152] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff8a37cc133]
[strallc:267152] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff8a37cccf7]
[strallc:267152] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BLASUnitTests(main+0x4f)[0x556c5799f08f]
[strallc:267152] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff89e429d90]
[strallc:267152] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff89e429e40]
[strallc:267152] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BLASUnitTests(_start+0x25)[0x556c5799f295]
[strallc:267152] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.79 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 20 07:06 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElectroThermalUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

[strallc:267164] *** Process received signal ***
[strallc:267164] Signal: Floating point exception (8)
[strallc:267164] Signal code: Invalid floating point operation (7)
[strallc:267164] Failing at address: 0x7f7727f48120
[strallc:267164] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f778fe42520]
[strallc:267164] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7727f48120]
[strallc:267164] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7727ec8c1a]
[strallc:267164] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7727f683e3]
[strallc:267164] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7727c64a13]
[strallc:267164] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7727d20ce5]
[strallc:267164] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7779ab52c3]
[strallc:267164] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7779abe7f9]
[strallc:267164] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7779a5f628]
[strallc:267164] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7779a62c2d]
[strallc:267164] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7779a62ea9]
[strallc:267164] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f77909ddd23]
[strallc:267164] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7791149b0f]
[strallc:267164] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f77911593e5]
[strallc:267164] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f77b262135d]
[strallc:267164] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f77b2621585]
[strallc:267164] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55719babf0a2]
[strallc:267164] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f77b249125b]
[strallc:267164] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f77b2497223]
[strallc:267164] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f77b2499133]
[strallc:267164] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f77b2499cf7]
[strallc:267164] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55719bab72ef]
[strallc:267164] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f778fe29d90]
[strallc:267164] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f778fe29e40]
[strallc:267164] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55719bab74f5]
[strallc:267164] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 20 07:06 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.62e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000307 sec)
[strallc:267176] *** Process received signal ***
[strallc:267176] Signal: Floating point exception (8)
[strallc:267176] Signal code: Invalid floating point operation (7)
[strallc:267176] Failing at address: 0x7f7433148120
[strallc:267176] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f749b042520]
[strallc:267176] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7433148120]
[strallc:267176] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f74330c8c1a]
[strallc:267176] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f74331683e3]
[strallc:267176] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7432e64a13]
[strallc:267176] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7432f20ce5]
[strallc:267176] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7484cb52c3]
[strallc:267176] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7484cbe7f9]
[strallc:267176] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7484c5f628]
[strallc:267176] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7484c62c2d]
[strallc:267176] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7484c62ea9]
[strallc:267176] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f749b6cbd23]
[strallc:267176] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f749b749b0f]
[strallc:267176] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f749b7593e5]
[strallc:267176] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f74bd68b35d]
[strallc:267176] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f74bd68b585]
[strallc:267176] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f375181408]
[strallc:267176] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f749c3c425b]
[strallc:267176] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f749c3ca223]
[strallc:267176] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f749c3cc133]
[strallc:267176] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f749c3cccf7]
[strallc:267176] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55f3751788ff]
[strallc:267176] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f749b029d90]
[strallc:267176] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f749b029e40]
[strallc:267176] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55f375178b05]
[strallc:267176] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 20 07:06 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.39e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000164 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000104 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.85e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.77e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.29e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.18e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.56e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.28e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.67e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.19e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.02e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000106 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.03e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.71e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.69e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.49e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.42e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.38e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)

Total Time: 0.00147 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 20 07:06 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000366 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.88e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000249 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000963 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000156 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000981 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000114 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000432 sec)

Total Time: 0.0035 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 20 07:06 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runMaterialBasisUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.76e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000212 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.49e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000138 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000117 sec)

Total Time: 0.000628 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 20 07:06 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runReadDataUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.64e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.92e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.23e-05 sec)
[strallc:267224] *** Process received signal ***
[strallc:267224] Signal: Floating point exception (8)
[strallc:267224] Signal code: Invalid floating point operation (7)
[strallc:267224] Failing at address: 0x7f7f43148120
[strallc:267224] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7fab042520]
[strallc:267224] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7f43148120]
[strallc:267224] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7f430c8c1a]
[strallc:267224] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7f431683e3]
[strallc:267224] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7f42e64a13]
[strallc:267224] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7f42f20ce5]
[strallc:267224] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7f94cb52c3]
[strallc:267224] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7f94cbe7f9]
[strallc:267224] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7f94c5f628]
[strallc:267224] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7f94c62c2d]
[strallc:267224] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7f94c62ea9]
[strallc:267224] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7fcd64fd23]
[strallc:267224] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7fac349b0f]
[strallc:267224] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7fac3593e5]
[strallc:267224] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7fcd7b735d]
[strallc:267224] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7fcd7b7585]
[strallc:267224] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56314e4893c7]
[strallc:267224] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7fcd75a25b]
[strallc:267224] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7fcd760223]
[strallc:267224] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7fcd762133]
[strallc:267224] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7fcd762cf7]
[strallc:267224] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ReadDataUnitTests(main+0x4f)[0x56314e483eef]
[strallc:267224] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7fab029d90]
[strallc:267224] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7fab029e40]
[strallc:267224] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ReadDataUnitTests(_start+0x25)[0x56314e4840f5]
[strallc:267224] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 20 07:06 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:267236] *** Process received signal ***
[strallc:267236] Signal: Floating point exception (8)
[strallc:267236] Signal code: Invalid floating point operation (7)
[strallc:267236] Failing at address: 0x7f6687948120
[strallc:267236] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f66ef842520]
[strallc:267236] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6687948120]
[strallc:267236] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f66878c8c1a]
[strallc:267236] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f66879683e3]
[strallc:267236] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6687664a13]
[strallc:267236] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6687720ce5]
[strallc:267236] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f66d94b52c3]
[strallc:267236] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f66d94be7f9]
[strallc:267236] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f66d945f628]
[strallc:267236] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f66d9462c2d]
[strallc:267236] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f66d9462ea9]
[strallc:267236] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f66efecbd23]
[strallc:267236] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f66eff49b0f]
[strallc:267236] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f66eff593e5]
[strallc:267236] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6711e9535d]
[strallc:267236] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6711e95585]
[strallc:267236] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55a6fe147e74]
[strallc:267236] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f66f0bc425b]
[strallc:267236] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f66f0bca223]
[strallc:267236] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f66f0bcc133]
[strallc:267236] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f66f0bcccf7]
[strallc:267236] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55a6fe143eef]
[strallc:267236] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f66ef829d90]
[strallc:267236] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f66ef829e40]
[strallc:267236] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55a6fe1440f5]
[strallc:267236] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 20 07:06 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElementUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.03e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.5e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.61e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000112 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.55e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.97e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.17e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.92e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.98e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.47e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.14e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (2.97e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.68e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000176 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.16e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.74e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.46e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.76e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (8.59e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.59e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.19e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (7.68e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (5.45e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.41e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.57e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.82e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.71e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.81e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.32e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.15e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.08e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.45e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.09e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.07e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.36e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.29e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.53e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.35e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.25e-05 sec)
[strallc:267248] *** Process received signal ***
[strallc:267248] Signal: Floating point exception (8)
[strallc:267248] Signal code: Invalid floating point operation (7)
[strallc:267248] Failing at address: 0x7fb21d948120
[strallc:267248] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb2a6e42520]
[strallc:267248] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb21d948120]
[strallc:267248] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb21d8c8c1a]
[strallc:267248] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb21d9683e3]
[strallc:267248] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb21d664a13]
[strallc:267248] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb21d720ce5]
[strallc:267248] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb26f4b52c3]
[strallc:267248] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb26f4be7f9]
[strallc:267248] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb26f45f628]
[strallc:267248] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb26f462c2d]
[strallc:267248] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb26f462ea9]
[strallc:267248] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb2a6d96d23]
[strallc:267248] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb2a7549b0f]
[strallc:267248] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb2a75593e5]
[strallc:267248] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb2a80fc35d]
[strallc:267248] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb2a80fc585]
[strallc:267248] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x5614f0656cb1]
[strallc:267248] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb2a7c9125b]
[strallc:267248] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb2a7c97223]
[strallc:267248] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb2a7c99133]
[strallc:267248] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb2a7c99cf7]
[strallc:267248] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElementUnitTests(main+0x4f)[0x5614f061b98f]
[strallc:267248] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb2a6e29d90]
[strallc:267248] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb2a6e29e40]
[strallc:267248] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElementUnitTests(_start+0x25)[0x5614f061bb95]
[strallc:267248] *** End of error message ***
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
"runElementUnitTests" end time: Dec 20 07:06 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000268 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.69e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.85e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.55e-06 sec)

Total Time: 0.000416 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 20 07:06 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runTensorNormUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.00033 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000173 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.000749 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 20 07:06 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.78e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.71e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.48e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.47e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.83e-05 sec)

Total Time: 0.000295 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 20 07:06 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runThermostaticUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000149 sec)
[strallc:267296] *** Process received signal ***
[strallc:267296] Signal: Floating point exception (8)
[strallc:267296] Signal code: Invalid floating point operation (7)
[strallc:267296] Failing at address: 0x7f8d0b748120
[strallc:267296] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8d73642520]
[strallc:267296] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8d0b748120]
[strallc:267296] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8d0b6c8c1a]
[strallc:267296] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8d0b7683e3]
[strallc:267296] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8d0b464a13]
[strallc:267296] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8d0b520ce5]
[strallc:267296] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8d5d2b52c3]
[strallc:267296] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8d5d2be7f9]
[strallc:267296] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8d5d25f628]
[strallc:267296] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8d5d262c2d]
[strallc:267296] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8d5d262ea9]
[strallc:267296] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8d73ccbd23]
[strallc:267296] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8d73d49b0f]
[strallc:267296] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8d73d593e5]
[strallc:267296] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f8d95c6c35d]
[strallc:267296] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8d95c6c585]
[strallc:267296] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5635a0e2a4f8]
[strallc:267296] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8d749c425b]
[strallc:267296] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8d749ca223]
[strallc:267296] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8d749cc133]
[strallc:267296] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8d749cccf7]
[strallc:267296] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5635a0e1896f]
[strallc:267296] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8d73629d90]
[strallc:267296] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8d73629e40]
[strallc:267296] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5635a0e18b75]
[strallc:267296] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 20 07:06 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElastostaticUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-06)

Running unit tests ...

[strallc:267308] *** Process received signal ***
[strallc:267308] Signal: Floating point exception (8)
[strallc:267308] Signal code: Invalid floating point operation (7)
[strallc:267308] Failing at address: 0x7f7e4af48120
[strallc:267308] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7eb2e42520]
[strallc:267308] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7e4af48120]
[strallc:267308] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7e4aec8c1a]
[strallc:267308] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7e4af683e3]
[strallc:267308] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7e4ac64a13]
[strallc:267308] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7e4ad20ce5]
[strallc:267308] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7e9cab52c3]
[strallc:267308] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7e9cabe7f9]
[strallc:267308] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7e9ca5f628]
[strallc:267308] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7e9ca62c2d]
[strallc:267308] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7e9ca62ea9]
[strallc:267308] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7eb3596d23]
[strallc:267308] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7eb3990b0f]
[strallc:267308] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7eb39a03e5]
[strallc:267308] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7ed551135d]
[strallc:267308] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7ed5511585]
[strallc:267308] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x555ac308a1f3]
[strallc:267308] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7ed54b425b]
[strallc:267308] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7ed54ba223]
[strallc:267308] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7ed54bc133]
[strallc:267308] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7ed54bccf7]
[strallc:267308] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticUnitTests(main+0x4f)[0x555ac307813f]
[strallc:267308] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7eb2e29d90]
[strallc:267308] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7eb2e29e40]
[strallc:267308] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticUnitTests(_start+0x25)[0x555ac3078345]
[strallc:267308] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 20 07:06 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:267320] *** Process received signal ***
[strallc:267320] Signal: Floating point exception (8)
[strallc:267320] Signal code: Invalid floating point operation (7)
[strallc:267320] Failing at address: 0x7f21f2148120
[strallc:267320] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f225a042520]
[strallc:267320] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f21f2148120]
[strallc:267320] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f21f20c8c1a]
[strallc:267320] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f21f21683e3]
[strallc:267320] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f21f1e64a13]
[strallc:267320] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f21f1f20ce5]
[strallc:267320] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2243cb52c3]
[strallc:267320] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2243cbe7f9]
[strallc:267320] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2243c5f628]
[strallc:267320] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2243c62c2d]
[strallc:267320] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2243c62ea9]
[strallc:267320] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f225b705d23]
[strallc:267320] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f225ab90b0f]
[strallc:267320] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f225aba03e5]
[strallc:267320] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f227c7e135d]
[strallc:267320] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f227c7e1585]
[strallc:267320] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d4e78d0863]
[strallc:267320] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f225b7c425b]
[strallc:267320] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f225b7ca223]
[strallc:267320] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f225b7cc133]
[strallc:267320] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f225b7cccf7]
[strallc:267320] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55d4e78bcd5f]
[strallc:267320] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f225a029d90]
[strallc:267320] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f225a029e40]
[strallc:267320] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55d4e78bcf65]
[strallc:267320] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 20 07:06 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runThermoelasticUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

[strallc:267332] *** Process received signal ***
[strallc:267332] Signal: Floating point exception (8)
[strallc:267332] Signal code: Invalid floating point operation (7)
[strallc:267332] Failing at address: 0x7feacff48120
[strallc:267332] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7feb37e42520]
[strallc:267332] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7feacff48120]
[strallc:267332] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7feacfec8c1a]
[strallc:267332] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7feacff683e3]
[strallc:267332] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7feacfc64a13]
[strallc:267332] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7feacfd20ce5]
[strallc:267332] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7feb21ab52c3]
[strallc:267332] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7feb21abe7f9]
[strallc:267332] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7feb21a5f628]
[strallc:267332] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7feb21a62c2d]
[strallc:267332] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7feb21a62ea9]
[strallc:267332] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7feb38596d23]
[strallc:267332] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feb38970b0f]
[strallc:267332] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feb389803e5]
[strallc:267332] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7feb5a4ce605]
[strallc:267332] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55da0beb99e4]
[strallc:267332] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7feb5a47525b]
[strallc:267332] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7feb5a47b223]
[strallc:267332] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7feb5a47d133]
[strallc:267332] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7feb5a47dcf7]
[strallc:267332] [20] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55da0beb537f]
[strallc:267332] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7feb37e29d90]
[strallc:267332] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7feb37e29e40]
[strallc:267332] [23] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55da0beb5585]
[strallc:267332] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 20 07:06 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runAugLagStressUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.81e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000129 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.24e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.82e-05 sec)
[strallc:267344] *** Process received signal ***
[strallc:267344] Signal: Floating point exception (8)
[strallc:267344] Signal code: Invalid floating point operation (7)
[strallc:267344] Failing at address: 0x7f2c1e348120
[strallc:267344] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2c7c642520]
[strallc:267344] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c1e348120]
[strallc:267344] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c1e2c8c1a]
[strallc:267344] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c1e3683e3]
[strallc:267344] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c1e064a13]
[strallc:267344] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c1e120ce5]
[strallc:267344] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c6c0b52c3]
[strallc:267344] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c6c0be7f9]
[strallc:267344] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c6c05f628]
[strallc:267344] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c6c062c2d]
[strallc:267344] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c6c062ea9]
[strallc:267344] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2c81f05d23]
[strallc:267344] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2c7d949b0f]
[strallc:267344] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2c7d9593e5]
[strallc:267344] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2ca8c6335d]
[strallc:267344] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2ca8c63585]
[strallc:267344] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55872434280e]
[strallc:267344] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2c81fc425b]
[strallc:267344] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2c81fca223]
[strallc:267344] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2c81fcc133]
[strallc:267344] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2c81fcccf7]
[strallc:267344] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressUnitTests(main+0x4f)[0x558724330a6f]
[strallc:267344] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2c7c629d90]
[strallc:267344] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2c7c629e40]
[strallc:267344] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressUnitTests(_start+0x25)[0x558724330c75]
[strallc:267344] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 20 07:06 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElectrostaticsUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

[strallc:267356] *** Process received signal ***
[strallc:267356] Signal: Floating point exception (8)
[strallc:267356] Signal code: Invalid floating point operation (7)
[strallc:267356] Failing at address: 0x7fc1c9348120
[strallc:267356] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc231242520]
[strallc:267356] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc1c9348120]
[strallc:267356] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc1c92c8c1a]
[strallc:267356] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc1c93683e3]
[strallc:267356] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc1c9064a13]
[strallc:267356] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc1c9120ce5]
[strallc:267356] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc21aeb52c3]
[strallc:267356] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc21aebe7f9]
[strallc:267356] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc21ae5f628]
[strallc:267356] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc21ae62c2d]
[strallc:267356] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc21ae62ea9]
[strallc:267356] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc2318cbd23]
[strallc:267356] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc231949b0f]
[strallc:267356] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc2319593e5]
[strallc:267356] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc25389435d]
[strallc:267356] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc253894585]
[strallc:267356] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5638544c5b78]
[strallc:267356] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc2325c425b]
[strallc:267356] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc2325ca223]
[strallc:267356] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc2325cc133]
[strallc:267356] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc2325cccf7]
[strallc:267356] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5638544bfcaf]
[strallc:267356] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc231229d90]
[strallc:267356] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc231229e40]
[strallc:267356] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5638544bfeb5]
[strallc:267356] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 20 07:06 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElectroelasticUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1e-06)

Running unit tests ...

[strallc:267368] *** Process received signal ***
[strallc:267368] Signal: Floating point exception (8)
[strallc:267368] Signal code: Invalid floating point operation (7)
[strallc:267368] Failing at address: 0x7fa6b6148120
[strallc:267368] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa71e042520]
[strallc:267368] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa6b6148120]
[strallc:267368] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa6b60c8c1a]
[strallc:267368] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa6b61683e3]
[strallc:267368] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa6b5e64a13]
[strallc:267368] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa6b5f20ce5]
[strallc:267368] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa707cb52c3]
[strallc:267368] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa707cbe7f9]
[strallc:267368] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa707c5f628]
[strallc:267368] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa707c62c2d]
[strallc:267368] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa707c62ea9]
[strallc:267368] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa71e6cbd23]
[strallc:267368] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa71e749b0f]
[strallc:267368] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa71e7593e5]
[strallc:267368] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa74066835d]
[strallc:267368] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa740668585]
[strallc:267368] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55880cc90960]
[strallc:267368] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa71f3c425b]
[strallc:267368] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa71f3ca223]
[strallc:267368] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa71f3cc133]
[strallc:267368] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa71f3cccf7]
[strallc:267368] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55880cc8d8ff]
[strallc:267368] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa71e029d90]
[strallc:267368] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa71e029e40]
[strallc:267368] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55880cc8db05]
[strallc:267368] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 20 07:06 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

[strallc:267380] *** Process received signal ***
[strallc:267380] Signal: Floating point exception (8)
[strallc:267380] Signal code: Invalid floating point operation (7)
[strallc:267380] Failing at address: 0x7f2666948120
[strallc:267380] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f26ce842520]
[strallc:267380] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2666948120]
[strallc:267380] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f26668c8c1a]
[strallc:267380] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f26669683e3]
[strallc:267380] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2666664a13]
[strallc:267380] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2666720ce5]
[strallc:267380] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f26b84b52c3]
[strallc:267380] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f26b84be7f9]
[strallc:267380] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f26b845f628]
[strallc:267380] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f26b8462c2d]
[strallc:267380] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f26b8462ea9]
[strallc:267380] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f26cff05d23]
[strallc:267380] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f26cf390b0f]
[strallc:267380] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f26cf3a03e5]
[strallc:267380] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f26f0fa4605]
[strallc:267380] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x5567549c77c3]
[strallc:267380] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f26cffc425b]
[strallc:267380] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f26cffca223]
[strallc:267380] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f26cffcc133]
[strallc:267380] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f26cffcccf7]
[strallc:267380] [20] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5567549c44cf]
[strallc:267380] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f26ce829d90]
[strallc:267380] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f26ce829e40]
[strallc:267380] [23] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5567549c46d5]
[strallc:267380] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 20 07:06 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.2e-06)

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
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000125 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000065 s

TachoSolver: Release
====================
[Passed] (0.000987 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000313 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000016 s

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
[Passed] (0.000521 sec)
[strallc:267392] *** Process received signal ***
[strallc:267392] Signal: Floating point exception (8)
[strallc:267392] Signal code: Invalid floating point operation (7)
[strallc:267392] Failing at address: 0x7f175dd48120
[strallc:267392] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f17c3442520]
[strallc:267392] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f175dd48120]
[strallc:267392] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f175dcc8c1a]
[strallc:267392] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f175dd683e3]
[strallc:267392] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f175da64a13]
[strallc:267392] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f175db20ce5]
[strallc:267392] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1784eb52c3]
[strallc:267392] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1784ebe7f9]
[strallc:267392] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1784e5f628]
[strallc:267392] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1784e62c2d]
[strallc:267392] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1784e62ea9]
[strallc:267392] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f17c3b96d23]
[strallc:267392] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f17c3f90b0f]
[strallc:267392] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f17c3fa03e5]
[strallc:267392] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f17e87cc35d]
[strallc:267392] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f17e87cc585]
[strallc:267392] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5603b7aac0f6]
[strallc:267392] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f17c773125b]
[strallc:267392] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f17c7737223]
[strallc:267392] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f17c7739133]
[strallc:267392] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f17c7739cf7]
[strallc:267392] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5603b7a91adf]
[strallc:267392] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f17c3429d90]
[strallc:267392] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f17c3429e40]
[strallc:267392] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5603b7a91ce5]
[strallc:267392] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 20 07:06 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000188 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000121 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000179 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000179 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000175 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000127 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000119 sec)
[strallc:267404] *** Process received signal ***
[strallc:267404] Signal: Floating point exception (8)
[strallc:267404] Signal code: Invalid floating point operation (7)
[strallc:267404] Failing at address: 0x7f3c5ef48120
[strallc:267404] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3cbd242520]
[strallc:267404] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3c5ef48120]
[strallc:267404] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3c5eec8c1a]
[strallc:267404] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3c5ef683e3]
[strallc:267404] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3c5ec64a13]
[strallc:267404] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3c5ed20ce5]
[strallc:267404] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3caccb52c3]
[strallc:267404] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3caccbe7f9]
[strallc:267404] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3cacc5f628]
[strallc:267404] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3cacc62c2d]
[strallc:267404] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3cacc62ea9]
[strallc:267404] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3cbe596d23]
[strallc:267404] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3cc2749b0f]
[strallc:267404] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3cc27593e5]
[strallc:267404] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3ce98d235d]
[strallc:267404] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3ce98d2585]
[strallc:267404] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55746fe16e09]
[strallc:267404] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3ce987525b]
[strallc:267404] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3ce987b223]
[strallc:267404] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3ce987d133]
[strallc:267404] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3ce987dcf7]
[strallc:267404] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55746fe0be1f]
[strallc:267404] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3cbd229d90]
[strallc:267404] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3cbd229e40]
[strallc:267404] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55746fe0c025]
[strallc:267404] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 20 07:06 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-06)

Running unit tests ...

[strallc:267416] *** Process received signal ***
[strallc:267416] Signal: Floating point exception (8)
[strallc:267416] Signal code: Invalid floating point operation (7)
[strallc:267416] Failing at address: 0x7f03ad748120
[strallc:267416] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f040ba42520]
[strallc:267416] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f03ad748120]
[strallc:267416] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f03ad6c8c1a]
[strallc:267416] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f03ad7683e3]
[strallc:267416] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f03ad464a13]
[strallc:267416] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f03ad520ce5]
[strallc:267416] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f03fb4b52c3]
[strallc:267416] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f03fb4be7f9]
[strallc:267416] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f03fb45f628]
[strallc:267416] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f03fb462c2d]
[strallc:267416] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f03fb462ea9]
[strallc:267416] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f040c5ddd23]
[strallc:267416] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f040cd49b0f]
[strallc:267416] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f040cd593e5]
[strallc:267416] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f043803535d]
[strallc:267416] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0438035585]
[strallc:267416] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55ec9d468e95]
[strallc:267416] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f041133125b]
[strallc:267416] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0411337223]
[strallc:267416] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0411339133]
[strallc:267416] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0411339cf7]
[strallc:267416] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55ec9d45efef]
[strallc:267416] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f040ba29d90]
[strallc:267416] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f040ba29e40]
[strallc:267416] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55ec9d45f1f5]
[strallc:267416] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 20 07:06 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 20 07:06 MST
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
             time for copying A into supernodes:                0.000084 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000137 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000075 s
             total time spent:                                  0.000087 s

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
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000043 s

TachoSolver: Release
====================
[Passed] (0.697 sec)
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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000019 s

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
[Passed] (0.0258 sec)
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
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000045 s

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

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
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000047 s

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
             total time spent:                                  0.000111 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000053 s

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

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
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
[Passed] (0.252 sec)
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
[Passed] (0.0316 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000027 s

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
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000037 s

TachoSolver: Release
====================
[Passed] (0.0276 sec)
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
             time for numeric factorization:                    0.000038 s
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
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000048 s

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
             total time spent:                                  0.000057 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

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
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000058 s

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
             time for extra work e.g.,copy rhs:                 0.000020 s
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000076 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000065 s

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
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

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
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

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
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000106 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000060 s
             total time spent:                                  0.000077 s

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
[Passed] (0.269 sec)

Total Time: 1.3 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.49 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 20 07:06 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 20 07:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.15e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000151 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.47e-05 sec)
[strallc:267441] *** Process received signal ***
[strallc:267441] Signal: Floating point exception (8)
[strallc:267441] Signal code: Invalid floating point operation (7)
[strallc:267441] Failing at address: 0x7fc631548120
[strallc:267441] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc699442520]
[strallc:267441] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc631548120]
[strallc:267441] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc6314c8c1a]
[strallc:267441] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc6315683e3]
[strallc:267441] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc631264a13]
[strallc:267441] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc631320ce5]
[strallc:267441] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc6830b52c3]
[strallc:267441] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc6830be7f9]
[strallc:267441] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc68305f628]
[strallc:267441] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc683062c2d]
[strallc:267441] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc683062ea9]
[strallc:267441] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc699b96d23]
[strallc:267441] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc699f90b0f]
[strallc:267441] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc699fa03e5]
[strallc:267441] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc6bbb2d35d]
[strallc:267441] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc6bbb2d585]
[strallc:267441] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x555aea3f6e0b]
[strallc:267441] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc6bbad025b]
[strallc:267441] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc6bbad6223]
[strallc:267441] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc6bbad8133]
[strallc:267441] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc6bbad8cf7]
[strallc:267441] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x555aea3e02cf]
[strallc:267441] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc699429d90]
[strallc:267441] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc699429e40]
[strallc:267441] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x555aea3e04d5]
[strallc:267441] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 20 07:07 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 20 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

Running unit tests ...

[strallc:267453] *** Process received signal ***
[strallc:267453] Signal: Floating point exception (8)
[strallc:267453] Signal code: Invalid floating point operation (7)
[strallc:267453] Failing at address: 0x7f3c02948120
[strallc:267453] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3c6a842520]
[strallc:267453] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3c02948120]
[strallc:267453] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3c028c8c1a]
[strallc:267453] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3c029683e3]
[strallc:267453] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3c02664a13]
[strallc:267453] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3c02720ce5]
[strallc:267453] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3c544b52c3]
[strallc:267453] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3c544be7f9]
[strallc:267453] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3c5445f628]
[strallc:267453] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3c54462c2d]
[strallc:267453] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3c54462ea9]
[strallc:267453] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3c6bec6d23]
[strallc:267453] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3c6b390b0f]
[strallc:267453] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3c6b3a03e5]
[strallc:267453] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3c8cf7135d]
[strallc:267453] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3c8cf71585]
[strallc:267453] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55ce3da83d01]
[strallc:267453] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3c6bfc425b]
[strallc:267453] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3c6bfca223]
[strallc:267453] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3c6bfcc133]
[strallc:267453] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3c6bfcccf7]
[strallc:267453] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55ce3da6097f]
[strallc:267453] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3c6a829d90]
[strallc:267453] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3c6a829e40]
[strallc:267453] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55ce3da60b85]
[strallc:267453] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 20 07:07 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 20 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.91e-06)

Running unit tests ...

[strallc:267465] *** Process received signal ***
[strallc:267465] Signal: Floating point exception (8)
[strallc:267465] Signal code: Invalid floating point operation (7)
[strallc:267465] Failing at address: 0x7f2530948120
[strallc:267465] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f258ec42520]
[strallc:267465] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2530948120]
[strallc:267465] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f25308c8c1a]
[strallc:267465] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f25309683e3]
[strallc:267465] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2530664a13]
[strallc:267465] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-mm2eu7y7ya4s565zdhyzys3s2uqwpaf2/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2530720ce5]
[strallc:267465] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f257e6b52c3]
[strallc:267465] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f257e6be7f9]
[strallc:267465] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f257e65f628]
[strallc:267465] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f257e662c2d]
[strallc:267465] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xzfzjz4hszlw5r2roff2snvwfslh67za/lib/libnetcdf.so.19(nc__create+0x19)[0x7f257e662ea9]
[strallc:267465] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libexodus.so.14(ex_create_int+0x83)[0x7f25944cbd23]
[strallc:267465] [12] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2594549b0f]
[strallc:267465] [13] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f25945593e5]
[strallc:267465] [14] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f25bb3a735d]
[strallc:267465] [15] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f25bb3a7585]
[strallc:267465] [16] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55ebad44cad3]
[strallc:267465] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f259a3c425b]
[strallc:267465] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f259a3ca223]
[strallc:267465] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f259a3cc133]
[strallc:267465] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pyptdouychsglwjevfo4e5knfaa25vlw/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f259a3cccf7]
[strallc:267465] [21] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55ebad43b1ff]
[strallc:267465] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f258ec29d90]
[strallc:267465] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f258ec29e40]
[strallc:267465] [24] /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55ebad43b405]
[strallc:267465] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 20 07:07 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runTachoSolverUnitTests" start time: Dec 20 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.03e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.9403e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.483e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000074 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000126 s

ExternalInterface:: factorize time 0.000168112
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000057 s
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
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000394309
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

tacho:: solve time (10) = 0.00032616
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

ExternalInterface:: analyze time 4.9123e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

ExternalInterface:: factorize time 6.2457e-05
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
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000372258
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000009 s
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

tacho:: solve time (10) = 0.000350576
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00235 sec)

Total Time: 0.00244 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 20 07:07 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-t3t3t6buj4n2qt2asx7h35mvhhl6hcxk/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests
"runMeshMapUnitTests" start time: Dec 20 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0121 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00755 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00462 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00225 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00657 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000175 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.000101 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00615 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00617 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00575 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00297 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00683 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00643 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00352 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00685 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.218 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.26 sec)

Total Time: 8.59 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.72 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 20 07:07 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-zhf525c/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 20 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.6e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2.2e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000651 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 20 07:07 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 20 07:07 MST
