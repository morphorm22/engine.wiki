Start testing: Nov 15 03:52 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.53e-06)

Running unit tests ...

[strallc:641501] *** Process received signal ***
[strallc:641501] Signal: Floating point exception (8)
[strallc:641501] Signal code: Invalid floating point operation (7)
[strallc:641501] Failing at address: 0x7fc6cd948120
[strallc:641501] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc6d2c42520]
[strallc:641501] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc6cd948120]
[strallc:641501] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc6cd8c8c1a]
[strallc:641501] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc6cd9683e3]
[strallc:641501] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc6cd664a13]
[strallc:641501] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc6cd720ce5]
[strallc:641501] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc6cdcf02c3]
[strallc:641501] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc6cdcf97f9]
[strallc:641501] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc6cdc9a628]
[strallc:641501] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc6cdc9dc2d]
[strallc:641501] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc6cdc9dea9]
[strallc:641501] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc6d3d07d23]
[strallc:641501] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc6d3d8948f]
[strallc:641501] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc6d3d98d75]
[strallc:641501] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc6dc6d1da5]
[strallc:641501] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc6dc6d2285]
[strallc:641501] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55d782439796]
[strallc:641501] [17] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55d78243b1ad]
[strallc:641501] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc6d3eb91cb]
[strallc:641501] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc6d3ebf183]
[strallc:641501] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc6d3ec1093]
[strallc:641501] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc6d3ec1c57]
[strallc:641501] [22] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55d782411b7f]
[strallc:641501] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc6d2c29d90]
[strallc:641501] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc6d2c29e40]
[strallc:641501] [25] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55d782411c75]
[strallc:641501] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 15 03:52 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runBLASUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.93e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.95e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (6.9e-06 sec)
[strallc:641508] *** Process received signal ***
[strallc:641508] Signal: Floating point exception (8)
[strallc:641508] Signal code: Invalid floating point operation (7)
[strallc:641508] Failing at address: 0x7f62f7548120
[strallc:641508] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6306c42520]
[strallc:641508] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f62f7548120]
[strallc:641508] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f62f74c8c1a]
[strallc:641508] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f62f75683e3]
[strallc:641508] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f62f7264a13]
[strallc:641508] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f62f7320ce5]
[strallc:641508] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f62f78f02c3]
[strallc:641508] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f62f78f97f9]
[strallc:641508] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f62f789a628]
[strallc:641508] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f62f789dc2d]
[strallc:641508] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f62f789dea9]
[strallc:641508] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6307270d23]
[strallc:641508] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f63077a648f]
[strallc:641508] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f63077b5d75]
[strallc:641508] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6308023da5]
[strallc:641508] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6308024285]
[strallc:641508] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x562e617d2ca8]
[strallc:641508] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f63079e01cb]
[strallc:641508] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f63079e6183]
[strallc:641508] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f63079e8093]
[strallc:641508] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f63079e8c57]
[strallc:641508] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BLASUnitTests(main+0x4f)[0x562e617d09af]
[strallc:641508] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6306c29d90]
[strallc:641508] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6306c29e40]
[strallc:641508] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BLASUnitTests(_start+0x25)[0x562e617d0aa5]
[strallc:641508] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 15 03:52 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElectroThermalUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:641515] *** Process received signal ***
[strallc:641515] Signal: Floating point exception (8)
[strallc:641515] Signal code: Invalid floating point operation (7)
[strallc:641515] Failing at address: 0x7f7b26748120
[strallc:641515] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7b2ba42520]
[strallc:641515] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7b26748120]
[strallc:641515] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7b266c8c1a]
[strallc:641515] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7b267683e3]
[strallc:641515] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7b26464a13]
[strallc:641515] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7b26520ce5]
[strallc:641515] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7b26af02c3]
[strallc:641515] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7b26af97f9]
[strallc:641515] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7b26a9a628]
[strallc:641515] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7b26a9dc2d]
[strallc:641515] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7b26a9dea9]
[strallc:641515] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7b2c189d23]
[strallc:641515] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7b2cb0148f]
[strallc:641515] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7b2cb10d75]
[strallc:641515] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7b35448da5]
[strallc:641515] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7b35449285]
[strallc:641515] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55e2062cb712]
[strallc:641515] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7b352ee1cb]
[strallc:641515] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7b352f4183]
[strallc:641515] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7b352f6093]
[strallc:641515] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7b352f6c57]
[strallc:641515] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55e2062c944f]
[strallc:641515] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7b2ba29d90]
[strallc:641515] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7b2ba29e40]
[strallc:641515] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55e2062c9545]
[strallc:641515] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 15 03:52 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.57e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000356 sec)
[strallc:641522] *** Process received signal ***
[strallc:641522] Signal: Floating point exception (8)
[strallc:641522] Signal code: Invalid floating point operation (7)
[strallc:641522] Failing at address: 0x7f9075b48120
[strallc:641522] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f907ae42520]
[strallc:641522] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9075b48120]
[strallc:641522] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9075ac8c1a]
[strallc:641522] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9075b683e3]
[strallc:641522] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9075864a13]
[strallc:641522] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9075920ce5]
[strallc:641522] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9075ef02c3]
[strallc:641522] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9075ef97f9]
[strallc:641522] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9075e9a628]
[strallc:641522] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9075e9dc2d]
[strallc:641522] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9075e9dea9]
[strallc:641522] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f907b596d23]
[strallc:641522] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f907bf6648f]
[strallc:641522] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f907bf75d75]
[strallc:641522] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f908489eda5]
[strallc:641522] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f908489f285]
[strallc:641522] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5587a4f97d6e]
[strallc:641522] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f907c0b91cb]
[strallc:641522] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f907c0bf183]
[strallc:641522] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f907c0c1093]
[strallc:641522] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f907c0c1c57]
[strallc:641522] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5587a4f938df]
[strallc:641522] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f907ae29d90]
[strallc:641522] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f907ae29e40]
[strallc:641522] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5587a4f939d5]
[strallc:641522] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 15 03:52 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.5e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000184 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.00013 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.33e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.73e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.19e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.03e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.14e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.03e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.57e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.94e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000195 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.49e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.81e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.53e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (7.46e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.69e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.47e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.15e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.02e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.02e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)

Total Time: 0.00244 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 15 03:52 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000235 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.63e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000207 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00151 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000169 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00156 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000142 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000377 sec)

Total Time: 0.00442 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 15 03:52 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runMaterialBasisUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000496 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000159 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000143 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.0011 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 15 03:52 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runReadDataUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.11e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.9e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.4e-05 sec)
[strallc:641550] *** Process received signal ***
[strallc:641550] Signal: Floating point exception (8)
[strallc:641550] Signal code: Invalid floating point operation (7)
[strallc:641550] Failing at address: 0x7f6d3f148120
[strallc:641550] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6d44642520]
[strallc:641550] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6d3f148120]
[strallc:641550] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6d3f0c8c1a]
[strallc:641550] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6d3f1683e3]
[strallc:641550] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6d3ee64a13]
[strallc:641550] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6d3ef20ce5]
[strallc:641550] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6d3f4f02c3]
[strallc:641550] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6d3f4f97f9]
[strallc:641550] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6d3f49a628]
[strallc:641550] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6d3f49dc2d]
[strallc:641550] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6d3f49dea9]
[strallc:641550] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6d44cafd23]
[strallc:641550] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6d4577848f]
[strallc:641550] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6d45787d75]
[strallc:641550] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6d4deeeda5]
[strallc:641550] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6d4deef285]
[strallc:641550] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x562b8c002927]
[strallc:641550] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6d457e01cb]
[strallc:641550] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6d457e6183]
[strallc:641550] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6d457e8093]
[strallc:641550] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6d457e8c57]
[strallc:641550] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ReadDataUnitTests(main+0x4f)[0x562b8bffe57f]
[strallc:641550] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6d44629d90]
[strallc:641550] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6d44629e40]
[strallc:641550] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ReadDataUnitTests(_start+0x25)[0x562b8bffe675]
[strallc:641550] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 15 03:52 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

[strallc:641557] *** Process received signal ***
[strallc:641557] Signal: Floating point exception (8)
[strallc:641557] Signal code: Invalid floating point operation (7)
[strallc:641557] Failing at address: 0x7f0fc4f48120
[strallc:641557] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0fca242520]
[strallc:641557] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0fc4f48120]
[strallc:641557] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0fc4ec8c1a]
[strallc:641557] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0fc4f683e3]
[strallc:641557] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0fc4c64a13]
[strallc:641557] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0fc4d20ce5]
[strallc:641557] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0fc52f02c3]
[strallc:641557] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0fc52f97f9]
[strallc:641557] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0fc529a628]
[strallc:641557] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0fc529dc2d]
[strallc:641557] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0fc529dea9]
[strallc:641557] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0fcad96d23]
[strallc:641557] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0fd3cad48f]
[strallc:641557] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0fd3cbcd75]
[strallc:641557] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0fd3d8dda5]
[strallc:641557] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0fd3d8e285]
[strallc:641557] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x560b6c8f9b82]
[strallc:641557] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0fd3d5a1cb]
[strallc:641557] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0fd3d60183]
[strallc:641557] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0fd3d62093]
[strallc:641557] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0fd3d62c57]
[strallc:641557] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x560b6c8f73df]
[strallc:641557] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0fca229d90]
[strallc:641557] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0fca229e40]
[strallc:641557] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x560b6c8f74d5]
[strallc:641557] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 15 03:52 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElementUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.31e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (4.07e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.01e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.9e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.44e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.26e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.59e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.83e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.16e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.54e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.17e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.24e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.08e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000181 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000191 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.58e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.05e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.96e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.79e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.32e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000193 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (8.2e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.43e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.61e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.38e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (9e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.26e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.87e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.91e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.83e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.25e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.35e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.27e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.68e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.19e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.14e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.54e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.94e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.33e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.52e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (4.73e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.41e-05 sec)
[strallc:641564] *** Process received signal ***
[strallc:641564] Signal: Floating point exception (8)
[strallc:641564] Signal code: Invalid floating point operation (7)
[strallc:641564] Failing at address: 0x7f829f148120
[strallc:641564] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f82ad642520]
[strallc:641564] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f829f148120]
[strallc:641564] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f829f0c8c1a]
[strallc:641564] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f829f1683e3]
[strallc:641564] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f829ee64a13]
[strallc:641564] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f829ef20ce5]
[strallc:641564] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f829f4f02c3]
[strallc:641564] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f829f4f97f9]
[strallc:641564] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f829f49a628]
[strallc:641564] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f829f49dc2d]
[strallc:641564] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f829f49dea9]
[strallc:641564] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f82ad870d23]
[strallc:641564] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f82adce148f]
[strallc:641564] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f82adcf0d75]
[strallc:641564] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f82ae393da5]
[strallc:641564] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f82ae394285]
[strallc:641564] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55791b86f9a8]
[strallc:641564] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f82ae2391cb]
[strallc:641564] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f82ae23f183]
[strallc:641564] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f82ae241093]
[strallc:641564] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f82ae241c57]
[strallc:641564] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElementUnitTests(main+0x4f)[0x55791b845e9f]
[strallc:641564] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f82ad629d90]
[strallc:641564] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f82ad629e40]
[strallc:641564] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElementUnitTests(_start+0x25)[0x55791b845f95]
[strallc:641564] *** End of error message ***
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
"runElementUnitTests" end time: Nov 15 03:52 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.41e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000704 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.00017 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.49e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.68e-05 sec)

Total Time: 0.00115 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 15 03:52 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runTensorNormUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.99e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000373 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000134 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.00076 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 15 03:52 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.03e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.48e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.58e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.9e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.47e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.97e-06 sec)

Total Time: 0.000139 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 15 03:52 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runThermostaticUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.32e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.00019 sec)
[strallc:641592] *** Process received signal ***
[strallc:641592] Signal: Floating point exception (8)
[strallc:641592] Signal code: Invalid floating point operation (7)
[strallc:641592] Failing at address: 0x7fe197148120
[strallc:641592] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe19c442520]
[strallc:641592] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe197148120]
[strallc:641592] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe1970c8c1a]
[strallc:641592] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe1971683e3]
[strallc:641592] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe196e64a13]
[strallc:641592] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe196f20ce5]
[strallc:641592] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe1974f02c3]
[strallc:641592] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe1974f97f9]
[strallc:641592] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe19749a628]
[strallc:641592] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe19749dc2d]
[strallc:641592] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe19749dea9]
[strallc:641592] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe19cf66d23]
[strallc:641592] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe19cfe848f]
[strallc:641592] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe19cff7d75]
[strallc:641592] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe1a5f0cda5]
[strallc:641592] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe1a5f0d285]
[strallc:641592] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c46a22ac78]
[strallc:641592] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe1a5ed91cb]
[strallc:641592] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe1a5edf183]
[strallc:641592] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe1a5ee1093]
[strallc:641592] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe1a5ee1c57]
[strallc:641592] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55c46a21a1ef]
[strallc:641592] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe19c429d90]
[strallc:641592] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe19c429e40]
[strallc:641592] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55c46a21a2e5]
[strallc:641592] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 15 03:52 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElastostaticUnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.18e-06)

Running unit tests ...

[strallc:641599] *** Process received signal ***
[strallc:641599] Signal: Floating point exception (8)
[strallc:641599] Signal code: Invalid floating point operation (7)
[strallc:641599] Failing at address: 0x7f9ab1148120
[strallc:641599] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9ab6442520]
[strallc:641599] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9ab1148120]
[strallc:641599] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9ab10c8c1a]
[strallc:641599] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9ab11683e3]
[strallc:641599] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9ab0e64a13]
[strallc:641599] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9ab0f20ce5]
[strallc:641599] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9ab14f02c3]
[strallc:641599] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9ab14f97f9]
[strallc:641599] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9ab149a628]
[strallc:641599] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9ab149dc2d]
[strallc:641599] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9ab149dea9]
[strallc:641599] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9ab6b96d23]
[strallc:641599] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9ab754048f]
[strallc:641599] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9ab754fd75]
[strallc:641599] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9abfe82da5]
[strallc:641599] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9abfe83285]
[strallc:641599] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55e3a4f6b323]
[strallc:641599] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9abfd281cb]
[strallc:641599] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9abfd2e183]
[strallc:641599] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9abfd30093]
[strallc:641599] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9abfd30c57]
[strallc:641599] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55e3a4f5b11f]
[strallc:641599] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9ab6429d90]
[strallc:641599] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9ab6429e40]
[strallc:641599] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55e3a4f5b215]
[strallc:641599] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 15 03:52 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 15 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

[strallc:641606] *** Process received signal ***
[strallc:641606] Signal: Floating point exception (8)
[strallc:641606] Signal code: Invalid floating point operation (7)
[strallc:641606] Failing at address: 0x7f567f148120
[strallc:641606] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5684442520]
[strallc:641606] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f567f148120]
[strallc:641606] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f567f0c8c1a]
[strallc:641606] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f567f1683e3]
[strallc:641606] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f567ee64a13]
[strallc:641606] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f567ef20ce5]
[strallc:641606] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f567f4f02c3]
[strallc:641606] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f567f4f97f9]
[strallc:641606] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f567f49a628]
[strallc:641606] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f567f49dc2d]
[strallc:641606] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f567f49dea9]
[strallc:641606] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5684b96d23]
[strallc:641606] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f568556a48f]
[strallc:641606] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5685579d75]
[strallc:641606] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f568dea7da5]
[strallc:641606] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f568dea8285]
[strallc:641606] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564b79a7f273]
[strallc:641606] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f56856b91cb]
[strallc:641606] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f56856bf183]
[strallc:641606] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f56856c1093]
[strallc:641606] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f56856c1c57]
[strallc:641606] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x564b79a6a95f]
[strallc:641606] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5684429d90]
[strallc:641606] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5684429e40]
[strallc:641606] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x564b79a6aa55]
[strallc:641606] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 15 03:53 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runThermoelasticUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.52e-06)

Running unit tests ...

[strallc:641613] *** Process received signal ***
[strallc:641613] Signal: Floating point exception (8)
[strallc:641613] Signal code: Invalid floating point operation (7)
[strallc:641613] Failing at address: 0x7fb933d48120
[strallc:641613] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb939042520]
[strallc:641613] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb933d48120]
[strallc:641613] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb933cc8c1a]
[strallc:641613] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb933d683e3]
[strallc:641613] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb933a64a13]
[strallc:641613] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb933b20ce5]
[strallc:641613] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb9340f02c3]
[strallc:641613] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb9340f97f9]
[strallc:641613] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb93409a628]
[strallc:641613] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb93409dc2d]
[strallc:641613] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb93409dea9]
[strallc:641613] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb9396afd23]
[strallc:641613] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb93a15848f]
[strallc:641613] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb93a167d75]
[strallc:641613] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fb9429fb540]
[strallc:641613] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55c7ba8dec89]
[strallc:641613] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb93a1e01cb]
[strallc:641613] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb93a1e6183]
[strallc:641613] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb93a1e8093]
[strallc:641613] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb93a1e8c57]
[strallc:641613] [20] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55c7ba8db90f]
[strallc:641613] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb939029d90]
[strallc:641613] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb939029e40]
[strallc:641613] [23] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55c7ba8dba05]
[strallc:641613] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 15 03:53 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runAugLagStressUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.36e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (3.82e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (1.77e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.37e-05 sec)
[strallc:641620] *** Process received signal ***
[strallc:641620] Signal: Floating point exception (8)
[strallc:641620] Signal code: Invalid floating point operation (7)
[strallc:641620] Failing at address: 0x7fa7a1948120
[strallc:641620] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa7a7e42520]
[strallc:641620] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa7a1948120]
[strallc:641620] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa7a18c8c1a]
[strallc:641620] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa7a19683e3]
[strallc:641620] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa7a1664a13]
[strallc:641620] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa7a1720ce5]
[strallc:641620] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa7a1cf02c3]
[strallc:641620] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa7a1cf97f9]
[strallc:641620] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa7a1c9a628]
[strallc:641620] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa7a1c9dc2d]
[strallc:641620] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa7a1c9dea9]
[strallc:641620] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa7a8996d23]
[strallc:641620] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa7a968248f]
[strallc:641620] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa7a9691d75]
[strallc:641620] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa7b1fc2da5]
[strallc:641620] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa7b1fc3285]
[strallc:641620] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55db99e1c138]
[strallc:641620] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa7b1f8f1cb]
[strallc:641620] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa7b1f95183]
[strallc:641620] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa7b1f97093]
[strallc:641620] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa7b1f97c57]
[strallc:641620] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55db99e1279f]
[strallc:641620] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa7a7e29d90]
[strallc:641620] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa7a7e29e40]
[strallc:641620] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55db99e12895]
[strallc:641620] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 15 03:53 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElectrostaticsUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.43e-06)

Running unit tests ...

[strallc:641627] *** Process received signal ***
[strallc:641627] Signal: Floating point exception (8)
[strallc:641627] Signal code: Invalid floating point operation (7)
[strallc:641627] Failing at address: 0x7f870df48120
[strallc:641627] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8713242520]
[strallc:641627] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f870df48120]
[strallc:641627] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f870dec8c1a]
[strallc:641627] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f870df683e3]
[strallc:641627] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f870dc64a13]
[strallc:641627] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f870dd20ce5]
[strallc:641627] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f870e2f02c3]
[strallc:641627] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f870e2f97f9]
[strallc:641627] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f870e29a628]
[strallc:641627] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f870e29dc2d]
[strallc:641627] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f870e29dea9]
[strallc:641627] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8713996d23]
[strallc:641627] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f871434048f]
[strallc:641627] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f871434fd75]
[strallc:641627] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f871cc7cda5]
[strallc:641627] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f871cc7d285]
[strallc:641627] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563b241b6748]
[strallc:641627] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f871cb221cb]
[strallc:641627] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f871cb28183]
[strallc:641627] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f871cb2a093]
[strallc:641627] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f871cb2ac57]
[strallc:641627] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x563b241b190f]
[strallc:641627] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8713229d90]
[strallc:641627] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8713229e40]
[strallc:641627] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x563b241b1a05]
[strallc:641627] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 15 03:53 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElectroelasticUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

[strallc:641634] *** Process received signal ***
[strallc:641634] Signal: Floating point exception (8)
[strallc:641634] Signal code: Invalid floating point operation (7)
[strallc:641634] Failing at address: 0x7f1267748120
[strallc:641634] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f126ca42520]
[strallc:641634] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1267748120]
[strallc:641634] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12676c8c1a]
[strallc:641634] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12677683e3]
[strallc:641634] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1267464a13]
[strallc:641634] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1267520ce5]
[strallc:641634] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1267af02c3]
[strallc:641634] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1267af97f9]
[strallc:641634] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1267a9a628]
[strallc:641634] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1267a9dc2d]
[strallc:641634] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1267a9dea9]
[strallc:641634] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f126d596d23]
[strallc:641634] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f12764b148f]
[strallc:641634] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f12764c0d75]
[strallc:641634] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1276591da5]
[strallc:641634] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1276592285]
[strallc:641634] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55facc9eced3]
[strallc:641634] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f127655e1cb]
[strallc:641634] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1276564183]
[strallc:641634] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1276566093]
[strallc:641634] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1276566c57]
[strallc:641634] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55facc9eaf5f]
[strallc:641634] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f126ca29d90]
[strallc:641634] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f126ca29e40]
[strallc:641634] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55facc9eb055]
[strallc:641634] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 15 03:53 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

[strallc:641641] *** Process received signal ***
[strallc:641641] Signal: Floating point exception (8)
[strallc:641641] Signal code: Invalid floating point operation (7)
[strallc:641641] Failing at address: 0x7f9040148120
[strallc:641641] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9045442520]
[strallc:641641] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9040148120]
[strallc:641641] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f90400c8c1a]
[strallc:641641] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f90401683e3]
[strallc:641641] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f903fe64a13]
[strallc:641641] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f903ff20ce5]
[strallc:641641] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f90404f02c3]
[strallc:641641] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f90404f97f9]
[strallc:641641] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f904049a628]
[strallc:641641] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f904049dc2d]
[strallc:641641] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f904049dea9]
[strallc:641641] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9045f96d23]
[strallc:641641] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f904eeb548f]
[strallc:641641] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f904eec4d75]
[strallc:641641] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f904ef93540]
[strallc:641641] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x563d6b693562]
[strallc:641641] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f904ef621cb]
[strallc:641641] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f904ef68183]
[strallc:641641] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f904ef6a093]
[strallc:641641] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f904ef6ac57]
[strallc:641641] [20] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x563d6b69184f]
[strallc:641641] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9045429d90]
[strallc:641641] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9045429e40]
[strallc:641641] [23] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x563d6b691945]
[strallc:641641] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 15 03:53 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.81e-06)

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
             time for numeric factorization:                    0.000219 s
             total time spent:                                  0.000250 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Release
====================
[Passed] (0.00089 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000227 sec)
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
             time for copying A into supernodes:                0.000004 s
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

TachoSolver: Release
====================
[Passed] (0.000199 sec)
[strallc:641648] *** Process received signal ***
[strallc:641648] Signal: Floating point exception (8)
[strallc:641648] Signal code: Invalid floating point operation (7)
[strallc:641648] Failing at address: 0x7f2819348120
[strallc:641648] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f281f442520]
[strallc:641648] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2819348120]
[strallc:641648] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f28192c8c1a]
[strallc:641648] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f28193683e3]
[strallc:641648] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2819064a13]
[strallc:641648] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2819120ce5]
[strallc:641648] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f28196f02c3]
[strallc:641648] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f28196f97f9]
[strallc:641648] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f281969a628]
[strallc:641648] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f281969dc2d]
[strallc:641648] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f281969dea9]
[strallc:641648] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f281fb96d23]
[strallc:641648] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f282051a48f]
[strallc:641648] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2820529d75]
[strallc:641648] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2829ab6da5]
[strallc:641648] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2829ab7285]
[strallc:641648] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55832a0bdb56]
[strallc:641648] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f282062a1cb]
[strallc:641648] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2820630183]
[strallc:641648] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2820632093]
[strallc:641648] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2820632c57]
[strallc:641648] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55832a0affff]
[strallc:641648] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f281f429d90]
[strallc:641648] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f281f429e40]
[strallc:641648] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55832a0b00f5]
[strallc:641648] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 15 03:53 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000208 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.8e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000112 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.34e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.78e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.28e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.11e-05 sec)
[strallc:641655] *** Process received signal ***
[strallc:641655] Signal: Floating point exception (8)
[strallc:641655] Signal code: Invalid floating point operation (7)
[strallc:641655] Failing at address: 0x7f6760748120
[strallc:641655] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6766c42520]
[strallc:641655] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6760748120]
[strallc:641655] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f67606c8c1a]
[strallc:641655] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f67607683e3]
[strallc:641655] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6760464a13]
[strallc:641655] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6760520ce5]
[strallc:641655] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6760af02c3]
[strallc:641655] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6760af97f9]
[strallc:641655] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6760a9a628]
[strallc:641655] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6760a9dc2d]
[strallc:641655] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6760a9dea9]
[strallc:641655] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6767784d23]
[strallc:641655] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6767d0148f]
[strallc:641655] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6767d10d75]
[strallc:641655] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6770d31da5]
[strallc:641655] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6770d32285]
[strallc:641655] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c6a25f1ca8]
[strallc:641655] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6770cfe1cb]
[strallc:641655] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6770d04183]
[strallc:641655] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6770d06093]
[strallc:641655] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6770d06c57]
[strallc:641655] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55c6a25e8e1f]
[strallc:641655] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6766c29d90]
[strallc:641655] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6766c29e40]
[strallc:641655] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55c6a25e8f15]
[strallc:641655] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 15 03:53 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

[strallc:641662] *** Process received signal ***
[strallc:641662] Signal: Floating point exception (8)
[strallc:641662] Signal code: Invalid floating point operation (7)
[strallc:641662] Failing at address: 0x7fbd93348120
[strallc:641662] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbd99842520]
[strallc:641662] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbd93348120]
[strallc:641662] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbd932c8c1a]
[strallc:641662] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbd933683e3]
[strallc:641662] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbd93064a13]
[strallc:641662] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbd93120ce5]
[strallc:641662] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbd936f02c3]
[strallc:641662] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbd936f97f9]
[strallc:641662] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbd9369a628]
[strallc:641662] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbd9369dc2d]
[strallc:641662] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbd9369dea9]
[strallc:641662] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbd9a389d23]
[strallc:641662] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbd9a90148f]
[strallc:641662] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbd9a910d75]
[strallc:641662] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbda39c8da5]
[strallc:641662] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbda39c9285]
[strallc:641662] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5599cea3a80f]
[strallc:641662] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbd9b1511cb]
[strallc:641662] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbd9b157183]
[strallc:641662] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbd9b159093]
[strallc:641662] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbd9b159c57]
[strallc:641662] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5599cea36d5f]
[strallc:641662] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbd99829d90]
[strallc:641662] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbd99829e40]
[strallc:641662] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5599cea36e55]
[strallc:641662] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 15 03:53 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.78e-06)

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
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000082 s
             total time spent:                                  0.000116 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000015 s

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
[Passed] (0.00668 sec)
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
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000012 s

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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000011 s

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
[Passed] (0.00404 sec)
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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.062995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.245455e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.646964e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.853252e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.277945e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.698407e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.300279e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.685044e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.425662e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.253995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.125029e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.234458e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.621976e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.336024e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.015791e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.349882e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.726296e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.444690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.538936e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.515540e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.509145e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.372959e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.392375e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.616306e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.486049e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.72146758e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     1.12976295e-12
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.44506629e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     4.29842828e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     3.83339582e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     3.99526634e-09
TachoSolver: Release
====================
[Passed] (0.0242 sec)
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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00386 sec)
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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000011 s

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
[Passed] (0.00386 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.522644e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.584753e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.404955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.914751e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.364472e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.555530e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.340575e-12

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.403888e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.733150e-12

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.356918e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.568502e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.604255e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.494182e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472085e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.175919e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.229037e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.763358e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.537313e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.920590e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.430868e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.160222e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857570e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.642089e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.649669e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.837002e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     7.86481991e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     6.36823927e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     7.88924481e-12
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.42953205e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     9.09538223e-10
1.00000000e-06     2.24863477e+00     2.24863480e+00     2.74660734e-08
TachoSolver: Release
====================
[Passed] (0.0181 sec)

Total Time: 0.0608 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 15 03:53 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.32e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (8.48e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.68e-05 sec)
[strallc:641676] *** Process received signal ***
[strallc:641676] Signal: Floating point exception (8)
[strallc:641676] Signal code: Invalid floating point operation (7)
[strallc:641676] Failing at address: 0x7fa380748120
[strallc:641676] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa385a42520]
[strallc:641676] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa380748120]
[strallc:641676] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa3806c8c1a]
[strallc:641676] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa3807683e3]
[strallc:641676] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa380464a13]
[strallc:641676] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa380520ce5]
[strallc:641676] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa380af02c3]
[strallc:641676] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa380af97f9]
[strallc:641676] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa380a9a628]
[strallc:641676] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa380a9dc2d]
[strallc:641676] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa380a9dea9]
[strallc:641676] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa386596d23]
[strallc:641676] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa386b2e48f]
[strallc:641676] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa386b3dd75]
[strallc:641676] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa38f54fda5]
[strallc:641676] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa38f550285]
[strallc:641676] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55bb3ae0f74b]
[strallc:641676] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa38f51c1cb]
[strallc:641676] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa38f522183]
[strallc:641676] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa38f524093]
[strallc:641676] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa38f524c57]
[strallc:641676] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55bb3adff29f]
[strallc:641676] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa385a29d90]
[strallc:641676] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa385a29e40]
[strallc:641676] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55bb3adff395]
[strallc:641676] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 15 03:53 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.18e-06)

Running unit tests ...

[strallc:641683] *** Process received signal ***
[strallc:641683] Signal: Floating point exception (8)
[strallc:641683] Signal code: Invalid floating point operation (7)
[strallc:641683] Failing at address: 0x7fb209748120
[strallc:641683] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb20ea42520]
[strallc:641683] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb209748120]
[strallc:641683] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb2096c8c1a]
[strallc:641683] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb2097683e3]
[strallc:641683] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb209464a13]
[strallc:641683] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb209520ce5]
[strallc:641683] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb209af02c3]
[strallc:641683] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb209af97f9]
[strallc:641683] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb209a9a628]
[strallc:641683] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb209a9dc2d]
[strallc:641683] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb209a9dea9]
[strallc:641683] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb20fb27d23]
[strallc:641683] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb20fba948f]
[strallc:641683] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb20fbb8d75]
[strallc:641683] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb2184f2da5]
[strallc:641683] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb2184f3285]
[strallc:641683] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5619bc147888]
[strallc:641683] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb20fcb91cb]
[strallc:641683] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb20fcbf183]
[strallc:641683] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb20fcc1093]
[strallc:641683] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb20fcc1c57]
[strallc:641683] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5619bc129aef]
[strallc:641683] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb20ea29d90]
[strallc:641683] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb20ea29e40]
[strallc:641683] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5619bc129be5]
[strallc:641683] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 15 03:53 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:641690] *** Process received signal ***
[strallc:641690] Signal: Floating point exception (8)
[strallc:641690] Signal code: Invalid floating point operation (7)
[strallc:641690] Failing at address: 0x7f40aa748120
[strallc:641690] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f40b0c42520]
[strallc:641690] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f40aa748120]
[strallc:641690] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f40aa6c8c1a]
[strallc:641690] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f40aa7683e3]
[strallc:641690] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f40aa464a13]
[strallc:641690] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f40aa520ce5]
[strallc:641690] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f40aaaf02c3]
[strallc:641690] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f40aaaf97f9]
[strallc:641690] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f40aaa9a628]
[strallc:641690] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f40aaa9dc2d]
[strallc:641690] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f40aaa9dea9]
[strallc:641690] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libexodus.so.14(ex_create_int+0x83)[0x7f40b1796d23]
[strallc:641690] [12] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f40b241948f]
[strallc:641690] [13] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f40b2428d75]
[strallc:641690] [14] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f40bad71da5]
[strallc:641690] [15] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f40bad72285]
[strallc:641690] [16] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55f50c802033]
[strallc:641690] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f40bad3e1cb]
[strallc:641690] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f40bad44183]
[strallc:641690] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f40bad46093]
[strallc:641690] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-nk7bncm3ougwp7q5ryobgbeqtp77ps3j/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f40bad46c57]
[strallc:641690] [21] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55f50c7f9bef]
[strallc:641690] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f40b0c29d90]
[strallc:641690] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f40b0c29e40]
[strallc:641690] [24] /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55f50c7f9ce5]
[strallc:641690] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 15 03:53 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runTachoSolverUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.17e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.5843e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.865e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000222 s
             total time spent:                                  0.000242 s

ExternalInterface:: factorize time 0.000257987
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000052 s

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

tacho:: solve time (10) = 0.000245602
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000003 s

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

tacho:: solve time (10) = 0.000170565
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

ExternalInterface:: analyze time 1.1395e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 4.191e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000095 s

ExternalInterface:: factorize time 0.000109751
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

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

tacho:: solve time (10) = 0.000168288
tacho:: relative error = 1.59389e-16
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
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000203711
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00139 sec)

Total Time: 0.00147 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 15 03:53 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests
"runMeshMapUnitTests" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.47e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0128 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00634 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00282 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00114 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00527 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.22e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (4.16e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00344 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00342 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00325 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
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
 [FAILED]  (0.00115 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00375 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00347 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -5.55112e-16) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -5.55112e-16) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -7.77156e-16) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(1, 1) = 6.66134e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 2.22045e-16) = 1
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
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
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
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00128 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00354 sec)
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

  Process name: [[45987,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.62 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 15 03:53 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-2rw5d5s/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 15 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (9e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (5e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000101 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.6e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.1e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.4e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.9e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000547 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 15 03:53 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 15 03:53 MST
