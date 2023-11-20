Start testing: Nov 20 03:53 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.82e-06)

Running unit tests ...

[strallc:2354605] *** Process received signal ***
[strallc:2354605] Signal: Floating point exception (8)
[strallc:2354605] Signal code: Invalid floating point operation (7)
[strallc:2354605] Failing at address: 0x7fadb3748120
[strallc:2354605] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fadb8a42520]
[strallc:2354605] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fadb3748120]
[strallc:2354605] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fadb36c8c1a]
[strallc:2354605] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fadb37683e3]
[strallc:2354605] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fadb3464a13]
[strallc:2354605] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fadb3520ce5]
[strallc:2354605] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fadb3af02c3]
[strallc:2354605] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fadb3af97f9]
[strallc:2354605] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fadb3a9a628]
[strallc:2354605] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fadb3a9dc2d]
[strallc:2354605] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fadb3a9dea9]
[strallc:2354605] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fadb9b27d23]
[strallc:2354605] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fadb9ba948f]
[strallc:2354605] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fadb9bb8d75]
[strallc:2354605] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fadc24eeda5]
[strallc:2354605] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fadc24ef285]
[strallc:2354605] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x556d752e0796]
[strallc:2354605] [17] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x556d752e21ad]
[strallc:2354605] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fadb9cb91cb]
[strallc:2354605] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fadb9cbf183]
[strallc:2354605] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fadb9cc1093]
[strallc:2354605] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fadb9cc1c57]
[strallc:2354605] [22] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x556d752b8b7f]
[strallc:2354605] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fadb8a29d90]
[strallc:2354605] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fadb8a29e40]
[strallc:2354605] [25] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x556d752b8c75]
[strallc:2354605] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 20 03:53 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runBLASUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (4.87e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (1.9e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000101 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (4.23e-06 sec)
[strallc:2354612] *** Process received signal ***
[strallc:2354612] Signal: Floating point exception (8)
[strallc:2354612] Signal code: Invalid floating point operation (7)
[strallc:2354612] Failing at address: 0x7f3d61148120
[strallc:2354612] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3d70842520]
[strallc:2354612] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3d61148120]
[strallc:2354612] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3d610c8c1a]
[strallc:2354612] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3d611683e3]
[strallc:2354612] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3d60e64a13]
[strallc:2354612] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3d60f20ce5]
[strallc:2354612] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3d614f02c3]
[strallc:2354612] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3d614f97f9]
[strallc:2354612] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3d6149a628]
[strallc:2354612] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3d6149dc2d]
[strallc:2354612] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3d6149dea9]
[strallc:2354612] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3d70eafd23]
[strallc:2354612] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3d713a348f]
[strallc:2354612] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3d713b2d75]
[strallc:2354612] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3d71b39da5]
[strallc:2354612] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3d71b3a285]
[strallc:2354612] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x556b5420eca8]
[strallc:2354612] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3d71b061cb]
[strallc:2354612] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3d71b0c183]
[strallc:2354612] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3d71b0e093]
[strallc:2354612] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3d71b0ec57]
[strallc:2354612] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(main+0x4f)[0x556b5420c9af]
[strallc:2354612] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3d70829d90]
[strallc:2354612] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3d70829e40]
[strallc:2354612] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_start+0x25)[0x556b5420caa5]
[strallc:2354612] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 20 03:53 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroThermalUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:2354619] *** Process received signal ***
[strallc:2354619] Signal: Floating point exception (8)
[strallc:2354619] Signal code: Invalid floating point operation (7)
[strallc:2354619] Failing at address: 0x7f297b148120
[strallc:2354619] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2980442520]
[strallc:2354619] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f297b148120]
[strallc:2354619] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f297b0c8c1a]
[strallc:2354619] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f297b1683e3]
[strallc:2354619] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f297ae64a13]
[strallc:2354619] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f297af20ce5]
[strallc:2354619] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f297b4f02c3]
[strallc:2354619] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f297b4f97f9]
[strallc:2354619] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f297b49a628]
[strallc:2354619] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f297b49dc2d]
[strallc:2354619] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f297b49dea9]
[strallc:2354619] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2980b96d23]
[strallc:2354619] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f298154048f]
[strallc:2354619] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f298154fd75]
[strallc:2354619] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2989e8cda5]
[strallc:2354619] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2989e8d285]
[strallc:2354619] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55ae47988712]
[strallc:2354619] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2989d321cb]
[strallc:2354619] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2989d38183]
[strallc:2354619] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2989d3a093]
[strallc:2354619] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2989d3ac57]
[strallc:2354619] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55ae4798644f]
[strallc:2354619] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2980429d90]
[strallc:2354619] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2980429e40]
[strallc:2354619] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55ae47986545]
[strallc:2354619] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 20 03:53 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000322 sec)
[strallc:2354626] *** Process received signal ***
[strallc:2354626] Signal: Floating point exception (8)
[strallc:2354626] Signal code: Invalid floating point operation (7)
[strallc:2354626] Failing at address: 0x7f5158348120
[strallc:2354626] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f515d642520]
[strallc:2354626] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5158348120]
[strallc:2354626] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f51582c8c1a]
[strallc:2354626] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f51583683e3]
[strallc:2354626] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5158064a13]
[strallc:2354626] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5158120ce5]
[strallc:2354626] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f51586f02c3]
[strallc:2354626] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f51586f97f9]
[strallc:2354626] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f515869a628]
[strallc:2354626] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f515869dc2d]
[strallc:2354626] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f515869dea9]
[strallc:2354626] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f515e714d23]
[strallc:2354626] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5166e9648f]
[strallc:2354626] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5166ea5d75]
[strallc:2354626] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f516702dda5]
[strallc:2354626] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f516702e285]
[strallc:2354626] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55e2cfe52d6e]
[strallc:2354626] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f515e7e01cb]
[strallc:2354626] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f515e7e6183]
[strallc:2354626] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f515e7e8093]
[strallc:2354626] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f515e7e8c57]
[strallc:2354626] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55e2cfe4e8df]
[strallc:2354626] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f515d629d90]
[strallc:2354626] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f515d629e40]
[strallc:2354626] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55e2cfe4e9d5]
[strallc:2354626] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 20 03:53 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.19e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000185 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000132 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.25e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.94e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.21e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.98e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.96e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.14e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.05e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.56e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.9e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000195 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.45e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.51e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.86e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.8e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.29e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.87e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.33e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.18e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.09e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.02e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6e-05 sec)

Total Time: 0.00242 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 20 03:53 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000232 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.9e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000197 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00151 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000157 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00149 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000141 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000374 sec)

Total Time: 0.0043 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 20 03:53 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMaterialBasisUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000469 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000156 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000156 sec)

Total Time: 0.00107 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 20 03:53 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runReadDataUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.71e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.25e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (6.67e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.39e-05 sec)
[strallc:2354654] *** Process received signal ***
[strallc:2354654] Signal: Floating point exception (8)
[strallc:2354654] Signal code: Invalid floating point operation (7)
[strallc:2354654] Failing at address: 0x7f8a77b48120
[strallc:2354654] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8a7ce42520]
[strallc:2354654] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8a77b48120]
[strallc:2354654] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8a77ac8c1a]
[strallc:2354654] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8a77b683e3]
[strallc:2354654] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8a77864a13]
[strallc:2354654] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8a77920ce5]
[strallc:2354654] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8a77ef02c3]
[strallc:2354654] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8a77ef97f9]
[strallc:2354654] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8a77e9a628]
[strallc:2354654] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8a77e9dc2d]
[strallc:2354654] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8a77e9dea9]
[strallc:2354654] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8a7d973d23]
[strallc:2354654] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8a7d9e848f]
[strallc:2354654] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8a7d9f7d75]
[strallc:2354654] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8a867f2da5]
[strallc:2354654] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8a867f3285]
[strallc:2354654] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55a217604927]
[strallc:2354654] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8a867bf1cb]
[strallc:2354654] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8a867c5183]
[strallc:2354654] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8a867c7093]
[strallc:2354654] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8a867c7c57]
[strallc:2354654] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(main+0x4f)[0x55a21760057f]
[strallc:2354654] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8a7ce29d90]
[strallc:2354654] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8a7ce29e40]
[strallc:2354654] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_start+0x25)[0x55a217600675]
[strallc:2354654] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 20 03:53 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

[strallc:2354661] *** Process received signal ***
[strallc:2354661] Signal: Floating point exception (8)
[strallc:2354661] Signal code: Invalid floating point operation (7)
[strallc:2354661] Failing at address: 0x7f0866748120
[strallc:2354661] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f086ba42520]
[strallc:2354661] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0866748120]
[strallc:2354661] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f08666c8c1a]
[strallc:2354661] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f08667683e3]
[strallc:2354661] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0866464a13]
[strallc:2354661] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0866520ce5]
[strallc:2354661] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0866af02c3]
[strallc:2354661] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0866af97f9]
[strallc:2354661] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0866a9a628]
[strallc:2354661] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0866a9dc2d]
[strallc:2354661] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0866a9dea9]
[strallc:2354661] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f086c596d23]
[strallc:2354661] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f08754b548f]
[strallc:2354661] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f08754c4d75]
[strallc:2354661] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0875595da5]
[strallc:2354661] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0875596285]
[strallc:2354661] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x5569e2f6ab82]
[strallc:2354661] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f08755621cb]
[strallc:2354661] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0875568183]
[strallc:2354661] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f087556a093]
[strallc:2354661] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f087556ac57]
[strallc:2354661] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x5569e2f683df]
[strallc:2354661] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f086ba29d90]
[strallc:2354661] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f086ba29e40]
[strallc:2354661] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x5569e2f684d5]
[strallc:2354661] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 20 03:53 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElementUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.27e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.86e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.93e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.69e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.08e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.27e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.95e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.44e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.92e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.42e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.42e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.95e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.39e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.31e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000182 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000179 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.41e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.04e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.92e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.81e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.22e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000127 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.36e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.16e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.44e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.32e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.47e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (2.99e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.05e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.06e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.93e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.69e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.16e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.39e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.98e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.2e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.45e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.11e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.17e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.52e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.88e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.37e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.26e-05 sec)
[strallc:2354668] *** Process received signal ***
[strallc:2354668] Signal: Floating point exception (8)
[strallc:2354668] Signal code: Invalid floating point operation (7)
[strallc:2354668] Failing at address: 0x7fcb59b48120
[strallc:2354668] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcb67e42520]
[strallc:2354668] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcb59b48120]
[strallc:2354668] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcb59ac8c1a]
[strallc:2354668] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcb59b683e3]
[strallc:2354668] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcb59864a13]
[strallc:2354668] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcb59920ce5]
[strallc:2354668] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcb59eb52c3]
[strallc:2354668] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcb59ebe7f9]
[strallc:2354668] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcb59e5f628]
[strallc:2354668] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcb59e62c2d]
[strallc:2354668] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcb59e62ea9]
[strallc:2354668] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcb68092d23]
[strallc:2354668] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcb685e848f]
[strallc:2354668] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcb685f7d75]
[strallc:2354668] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcb68ca3da5]
[strallc:2354668] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcb68ca4285]
[strallc:2354668] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55abe84fd9a8]
[strallc:2354668] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcb68b491cb]
[strallc:2354668] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcb68b4f183]
[strallc:2354668] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcb68b51093]
[strallc:2354668] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcb68b51c57]
[strallc:2354668] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(main+0x4f)[0x55abe84d3e9f]
[strallc:2354668] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcb67e29d90]
[strallc:2354668] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcb67e29e40]
[strallc:2354668] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_start+0x25)[0x55abe84d3f95]
[strallc:2354668] *** End of error message ***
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
"runElementUnitTests" end time: Nov 20 03:53 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000705 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000167 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.49e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.66e-05 sec)

Total Time: 0.00112 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 20 03:53 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTensorNormUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.4e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000365 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000132 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000105 sec)

Total Time: 0.000749 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 20 03:53 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.08e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.7e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.38e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.59e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.25e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.76e-06 sec)

Total Time: 0.000118 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 20 03:53 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermostaticUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000171 sec)
[strallc:2354696] *** Process received signal ***
[strallc:2354696] Signal: Floating point exception (8)
[strallc:2354696] Signal code: Invalid floating point operation (7)
[strallc:2354696] Failing at address: 0x7ff632148120
[strallc:2354696] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff637442520]
[strallc:2354696] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff632148120]
[strallc:2354696] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff6320c8c1a]
[strallc:2354696] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff6321683e3]
[strallc:2354696] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff631e64a13]
[strallc:2354696] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff631f20ce5]
[strallc:2354696] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff6324f02c3]
[strallc:2354696] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff6324f97f9]
[strallc:2354696] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff63249a628]
[strallc:2354696] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff63249dc2d]
[strallc:2354696] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff63249dea9]
[strallc:2354696] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff637f96d23]
[strallc:2354696] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff63853248f]
[strallc:2354696] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff638541d75]
[strallc:2354696] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff640f69da5]
[strallc:2354696] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff640f6a285]
[strallc:2354696] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5593e6f3dc78]
[strallc:2354696] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff640f361cb]
[strallc:2354696] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff640f3c183]
[strallc:2354696] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff640f3e093]
[strallc:2354696] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff640f3ec57]
[strallc:2354696] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5593e6f2d1ef]
[strallc:2354696] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff637429d90]
[strallc:2354696] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff637429e40]
[strallc:2354696] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5593e6f2d2e5]
[strallc:2354696] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 20 03:53 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.76e-06)

Running unit tests ...

[strallc:2354703] *** Process received signal ***
[strallc:2354703] Signal: Floating point exception (8)
[strallc:2354703] Signal code: Invalid floating point operation (7)
[strallc:2354703] Failing at address: 0x7f788c148120
[strallc:2354703] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7891442520]
[strallc:2354703] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f788c148120]
[strallc:2354703] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f788c0c8c1a]
[strallc:2354703] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f788c1683e3]
[strallc:2354703] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f788be64a13]
[strallc:2354703] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f788bf20ce5]
[strallc:2354703] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f788c4f02c3]
[strallc:2354703] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f788c4f97f9]
[strallc:2354703] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f788c49a628]
[strallc:2354703] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f788c49dc2d]
[strallc:2354703] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f788c49dea9]
[strallc:2354703] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7891f96d23]
[strallc:2354703] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f789251248f]
[strallc:2354703] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7892521d75]
[strallc:2354703] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f789af4bda5]
[strallc:2354703] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f789af4c285]
[strallc:2354703] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x561bfd69b323]
[strallc:2354703] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f789af181cb]
[strallc:2354703] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f789af1e183]
[strallc:2354703] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f789af20093]
[strallc:2354703] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f789af20c57]
[strallc:2354703] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(main+0x4f)[0x561bfd68b11f]
[strallc:2354703] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7891429d90]
[strallc:2354703] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7891429e40]
[strallc:2354703] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_start+0x25)[0x561bfd68b215]
[strallc:2354703] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 20 03:53 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.28e-06)

Running unit tests ...

[strallc:2354710] *** Process received signal ***
[strallc:2354710] Signal: Floating point exception (8)
[strallc:2354710] Signal code: Invalid floating point operation (7)
[strallc:2354710] Failing at address: 0x7ff6d0f48120
[strallc:2354710] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff6d6242520]
[strallc:2354710] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff6d0f48120]
[strallc:2354710] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff6d0ec8c1a]
[strallc:2354710] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff6d0f683e3]
[strallc:2354710] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff6d0c64a13]
[strallc:2354710] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff6d0d20ce5]
[strallc:2354710] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff6d12f02c3]
[strallc:2354710] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff6d12f97f9]
[strallc:2354710] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff6d129a628]
[strallc:2354710] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff6d129dc2d]
[strallc:2354710] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff6d129dea9]
[strallc:2354710] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff6d6d96d23]
[strallc:2354710] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff6dfcb448f]
[strallc:2354710] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff6dfcc3d75]
[strallc:2354710] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff6dfd94da5]
[strallc:2354710] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff6dfd95285]
[strallc:2354710] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564a90d1f273]
[strallc:2354710] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff6dfd611cb]
[strallc:2354710] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff6dfd67183]
[strallc:2354710] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff6dfd69093]
[strallc:2354710] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff6dfd69c57]
[strallc:2354710] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x564a90d0a95f]
[strallc:2354710] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff6d6229d90]
[strallc:2354710] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff6d6229e40]
[strallc:2354710] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x564a90d0aa55]
[strallc:2354710] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 20 03:53 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelasticUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.62e-06)

Running unit tests ...

[strallc:2354717] *** Process received signal ***
[strallc:2354717] Signal: Floating point exception (8)
[strallc:2354717] Signal code: Invalid floating point operation (7)
[strallc:2354717] Failing at address: 0x7f8de4148120
[strallc:2354717] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8de9442520]
[strallc:2354717] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8de4148120]
[strallc:2354717] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8de40c8c1a]
[strallc:2354717] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8de41683e3]
[strallc:2354717] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8de3e64a13]
[strallc:2354717] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8de3f20ce5]
[strallc:2354717] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8de44f02c3]
[strallc:2354717] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8de44f97f9]
[strallc:2354717] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8de449a628]
[strallc:2354717] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8de449dc2d]
[strallc:2354717] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8de449dea9]
[strallc:2354717] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8de9f96d23]
[strallc:2354717] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8dea51248f]
[strallc:2354717] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8dea521d75]
[strallc:2354717] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f8df2f4a540]
[strallc:2354717] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5563d7b20c89]
[strallc:2354717] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8df2f191cb]
[strallc:2354717] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8df2f1f183]
[strallc:2354717] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8df2f21093]
[strallc:2354717] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8df2f21c57]
[strallc:2354717] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5563d7b1d90f]
[strallc:2354717] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8de9429d90]
[strallc:2354717] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8de9429e40]
[strallc:2354717] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5563d7b1da05]
[strallc:2354717] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 20 03:53 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.57e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.21e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.12e-05 sec)
[strallc:2354724] *** Process received signal ***
[strallc:2354724] Signal: Floating point exception (8)
[strallc:2354724] Signal code: Invalid floating point operation (7)
[strallc:2354724] Failing at address: 0x7f1b19748120
[strallc:2354724] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1b1fc42520]
[strallc:2354724] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1b19748120]
[strallc:2354724] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1b196c8c1a]
[strallc:2354724] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1b197683e3]
[strallc:2354724] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1b19464a13]
[strallc:2354724] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1b19520ce5]
[strallc:2354724] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1b19af02c3]
[strallc:2354724] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1b19af97f9]
[strallc:2354724] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1b19a9a628]
[strallc:2354724] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1b19a9dc2d]
[strallc:2354724] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1b19a9dea9]
[strallc:2354724] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1b20d96d23]
[strallc:2354724] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1b2143948f]
[strallc:2354724] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1b21448d75]
[strallc:2354724] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1b29e59da5]
[strallc:2354724] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1b29e5a285]
[strallc:2354724] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5559309d9138]
[strallc:2354724] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1b29cff1cb]
[strallc:2354724] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1b29d05183]
[strallc:2354724] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1b29d07093]
[strallc:2354724] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1b29d07c57]
[strallc:2354724] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(main+0x4f)[0x5559309cf79f]
[strallc:2354724] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1b1fc29d90]
[strallc:2354724] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1b1fc29e40]
[strallc:2354724] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_start+0x25)[0x5559309cf895]
[strallc:2354724] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 20 03:53 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectrostaticsUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

Running unit tests ...

[strallc:2354731] *** Process received signal ***
[strallc:2354731] Signal: Floating point exception (8)
[strallc:2354731] Signal code: Invalid floating point operation (7)
[strallc:2354731] Failing at address: 0x7f2cc4548120
[strallc:2354731] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2cc9842520]
[strallc:2354731] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2cc4548120]
[strallc:2354731] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2cc44c8c1a]
[strallc:2354731] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2cc45683e3]
[strallc:2354731] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2cc4264a13]
[strallc:2354731] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2cc4320ce5]
[strallc:2354731] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2cc48f02c3]
[strallc:2354731] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2cc48f97f9]
[strallc:2354731] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2cc489a628]
[strallc:2354731] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2cc489dc2d]
[strallc:2354731] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2cc489dea9]
[strallc:2354731] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2cca373d23]
[strallc:2354731] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2cca3e848f]
[strallc:2354731] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2cca3f7d75]
[strallc:2354731] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2cd3329da5]
[strallc:2354731] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2cd332a285]
[strallc:2354731] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56424fd49748]
[strallc:2354731] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2cd32f61cb]
[strallc:2354731] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2cd32fc183]
[strallc:2354731] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2cd32fe093]
[strallc:2354731] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2cd32fec57]
[strallc:2354731] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56424fd4490f]
[strallc:2354731] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2cc9829d90]
[strallc:2354731] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2cc9829e40]
[strallc:2354731] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56424fd44a05]
[strallc:2354731] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 20 03:53 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroelasticUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.57e-06)

Running unit tests ...

[strallc:2354738] *** Process received signal ***
[strallc:2354738] Signal: Floating point exception (8)
[strallc:2354738] Signal code: Invalid floating point operation (7)
[strallc:2354738] Failing at address: 0x7f22c9748120
[strallc:2354738] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f22cea42520]
[strallc:2354738] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f22c9748120]
[strallc:2354738] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f22c96c8c1a]
[strallc:2354738] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f22c97683e3]
[strallc:2354738] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f22c9464a13]
[strallc:2354738] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f22c9520ce5]
[strallc:2354738] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f22c9af02c3]
[strallc:2354738] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f22c9af97f9]
[strallc:2354738] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f22c9a9a628]
[strallc:2354738] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f22c9a9dc2d]
[strallc:2354738] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f22c9a9dea9]
[strallc:2354738] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f22cf196d23]
[strallc:2354738] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f22cfb4048f]
[strallc:2354738] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f22cfb4fd75]
[strallc:2354738] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f22d847eda5]
[strallc:2354738] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f22d847f285]
[strallc:2354738] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55c5d81b5ed3]
[strallc:2354738] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f22d83241cb]
[strallc:2354738] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f22d832a183]
[strallc:2354738] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f22d832c093]
[strallc:2354738] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f22d832cc57]
[strallc:2354738] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55c5d81b3f5f]
[strallc:2354738] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f22cea29d90]
[strallc:2354738] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f22cea29e40]
[strallc:2354738] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55c5d81b4055]
[strallc:2354738] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 20 03:53 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

[strallc:2354745] *** Process received signal ***
[strallc:2354745] Signal: Floating point exception (8)
[strallc:2354745] Signal code: Invalid floating point operation (7)
[strallc:2354745] Failing at address: 0x7fd2a0748120
[strallc:2354745] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd2a5a42520]
[strallc:2354745] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd2a0748120]
[strallc:2354745] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd2a06c8c1a]
[strallc:2354745] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd2a07683e3]
[strallc:2354745] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd2a0464a13]
[strallc:2354745] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd2a0520ce5]
[strallc:2354745] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd2a0af02c3]
[strallc:2354745] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd2a0af97f9]
[strallc:2354745] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd2a0a9a628]
[strallc:2354745] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd2a0a9dc2d]
[strallc:2354745] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd2a0a9dea9]
[strallc:2354745] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd2a6b14d23]
[strallc:2354745] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd2af29548f]
[strallc:2354745] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd2af2a4d75]
[strallc:2354745] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fd2af42a540]
[strallc:2354745] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5639ab1ea562]
[strallc:2354745] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd2a6be01cb]
[strallc:2354745] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd2a6be6183]
[strallc:2354745] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd2a6be8093]
[strallc:2354745] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd2a6be8c57]
[strallc:2354745] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5639ab1e884f]
[strallc:2354745] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd2a5a29d90]
[strallc:2354745] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd2a5a29e40]
[strallc:2354745] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5639ab1e8945]
[strallc:2354745] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 20 03:53 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.66e-06)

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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000220 s
             total time spent:                                  0.000258 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000052 s
             total time spent:                                  0.000058 s

TachoSolver: Release
====================
[Passed] (0.000892 sec)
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
[Passed] (0.000195 sec)
[strallc:2354752] *** Process received signal ***
[strallc:2354752] Signal: Floating point exception (8)
[strallc:2354752] Signal code: Invalid floating point operation (7)
[strallc:2354752] Failing at address: 0x7f2ddad48120
[strallc:2354752] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2de0e42520]
[strallc:2354752] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2ddad48120]
[strallc:2354752] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2ddacc8c1a]
[strallc:2354752] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2ddad683e3]
[strallc:2354752] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2ddaa64a13]
[strallc:2354752] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2ddab20ce5]
[strallc:2354752] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2ddb0f02c3]
[strallc:2354752] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2ddb0f97f9]
[strallc:2354752] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2ddb09a628]
[strallc:2354752] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2ddb09dc2d]
[strallc:2354752] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2ddb09dea9]
[strallc:2354752] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2de1573d23]
[strallc:2354752] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2de15e848f]
[strallc:2354752] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2de15f7d75]
[strallc:2354752] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2deb49dda5]
[strallc:2354752] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2deb49e285]
[strallc:2354752] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x563db0c53b56]
[strallc:2354752] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2de202a1cb]
[strallc:2354752] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2de2030183]
[strallc:2354752] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2de2032093]
[strallc:2354752] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2de2032c57]
[strallc:2354752] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x563db0c45fff]
[strallc:2354752] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2de0e29d90]
[strallc:2354752] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2de0e29e40]
[strallc:2354752] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x563db0c460f5]
[strallc:2354752] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 20 03:53 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000205 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.64e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000111 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.19e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.41e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.14e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.01e-05 sec)
[strallc:2354759] *** Process received signal ***
[strallc:2354759] Signal: Floating point exception (8)
[strallc:2354759] Signal code: Invalid floating point operation (7)
[strallc:2354759] Failing at address: 0x7f3b4f148120
[strallc:2354759] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3b55642520]
[strallc:2354759] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3b4f148120]
[strallc:2354759] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3b4f0c8c1a]
[strallc:2354759] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3b4f1683e3]
[strallc:2354759] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3b4ee64a13]
[strallc:2354759] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3b4ef20ce5]
[strallc:2354759] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3b4f4f02c3]
[strallc:2354759] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3b4f4f97f9]
[strallc:2354759] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3b4f49a628]
[strallc:2354759] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3b4f49dc2d]
[strallc:2354759] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3b4f49dea9]
[strallc:2354759] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3b55d96d23]
[strallc:2354759] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3b5674048f]
[strallc:2354759] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3b5674fd75]
[strallc:2354759] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3b5f6bbda5]
[strallc:2354759] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3b5f6bc285]
[strallc:2354759] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a2d731fca8]
[strallc:2354759] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3b56eb91cb]
[strallc:2354759] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3b56ebf183]
[strallc:2354759] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3b56ec1093]
[strallc:2354759] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3b56ec1c57]
[strallc:2354759] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55a2d7316e1f]
[strallc:2354759] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3b55629d90]
[strallc:2354759] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3b55629e40]
[strallc:2354759] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55a2d7316f15]
[strallc:2354759] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 20 03:53 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:2354766] *** Process received signal ***
[strallc:2354766] Signal: Floating point exception (8)
[strallc:2354766] Signal code: Invalid floating point operation (7)
[strallc:2354766] Failing at address: 0x7f3726d48120
[strallc:2354766] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f372d242520]
[strallc:2354766] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3726d48120]
[strallc:2354766] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3726cc8c1a]
[strallc:2354766] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3726d683e3]
[strallc:2354766] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3726a64a13]
[strallc:2354766] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3726b20ce5]
[strallc:2354766] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f37270f02c3]
[strallc:2354766] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f37270f97f9]
[strallc:2354766] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f372709a628]
[strallc:2354766] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f372709dc2d]
[strallc:2354766] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f372709dea9]
[strallc:2354766] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f372ea2ed23]
[strallc:2354766] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f372eab048f]
[strallc:2354766] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f372eabfd75]
[strallc:2354766] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3737481da5]
[strallc:2354766] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3737482285]
[strallc:2354766] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55bb636df80f]
[strallc:2354766] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f372ebe01cb]
[strallc:2354766] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f372ebe6183]
[strallc:2354766] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f372ebe8093]
[strallc:2354766] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f372ebe8c57]
[strallc:2354766] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55bb636dbd5f]
[strallc:2354766] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f372d229d90]
[strallc:2354766] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f372d229e40]
[strallc:2354766] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55bb636dbe55]
[strallc:2354766] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 20 03:53 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.7e-06)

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
             time for copying A into supernodes:                0.000064 s
             time for numeric factorization:                    0.000087 s
             total time spent:                                  0.000151 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000063 s
             total time spent:                                  0.000070 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000012 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

TachoSolver: Release
====================
[Passed] (0.0151 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000012 s
             total time spent:                                  0.000019 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000011 s
             total time spent:                                  0.000018 s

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
[Passed] (0.00688 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.062995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.245455e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.646964e-13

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
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000036 s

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
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.698407e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.685044e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.253995e-13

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
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000034 s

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
[Passed] (0.0196 sec)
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
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000013 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00406 sec)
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
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000012 s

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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000012 s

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
[Passed] (0.00395 sec)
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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000016 s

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
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.604255e-12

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
             total time spent:                                  0.000034 s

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
[Passed] (0.0183 sec)

Total Time: 0.0681 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 20 03:53 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.83e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.88e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.03e-05 sec)
[strallc:2354780] *** Process received signal ***
[strallc:2354780] Signal: Floating point exception (8)
[strallc:2354780] Signal code: Invalid floating point operation (7)
[strallc:2354780] Failing at address: 0x7fe483348120
[strallc:2354780] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe488642520]
[strallc:2354780] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe483348120]
[strallc:2354780] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe4832c8c1a]
[strallc:2354780] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe4833683e3]
[strallc:2354780] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe483064a13]
[strallc:2354780] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe483120ce5]
[strallc:2354780] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe4836f02c3]
[strallc:2354780] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe4836f97f9]
[strallc:2354780] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe48369a628]
[strallc:2354780] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe48369dc2d]
[strallc:2354780] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe48369dea9]
[strallc:2354780] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe489189d23]
[strallc:2354780] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe48970c48f]
[strallc:2354780] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe48971bd75]
[strallc:2354780] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe49212cda5]
[strallc:2354780] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe49212d285]
[strallc:2354780] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x564ac001474b]
[strallc:2354780] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe4920f91cb]
[strallc:2354780] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe4920ff183]
[strallc:2354780] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe492101093]
[strallc:2354780] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe492101c57]
[strallc:2354780] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x564ac000429f]
[strallc:2354780] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe488629d90]
[strallc:2354780] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe488629e40]
[strallc:2354780] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x564ac0004395]
[strallc:2354780] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 20 03:53 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.65e-06)

Running unit tests ...

[strallc:2354787] *** Process received signal ***
[strallc:2354787] Signal: Floating point exception (8)
[strallc:2354787] Signal code: Invalid floating point operation (7)
[strallc:2354787] Failing at address: 0x7f17dfd48120
[strallc:2354787] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f17e5042520]
[strallc:2354787] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f17dfd48120]
[strallc:2354787] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f17dfcc8c1a]
[strallc:2354787] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f17dfd683e3]
[strallc:2354787] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f17dfa64a13]
[strallc:2354787] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f17dfb20ce5]
[strallc:2354787] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f17e00f02c3]
[strallc:2354787] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f17e00f97f9]
[strallc:2354787] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f17e009a628]
[strallc:2354787] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f17e009dc2d]
[strallc:2354787] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f17e009dea9]
[strallc:2354787] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f17e5b96d23]
[strallc:2354787] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f17eeaca48f]
[strallc:2354787] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f17eead9d75]
[strallc:2354787] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f17eebaada5]
[strallc:2354787] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f17eebab285]
[strallc:2354787] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563e6f699888]
[strallc:2354787] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f17eeb771cb]
[strallc:2354787] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f17eeb7d183]
[strallc:2354787] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f17eeb7f093]
[strallc:2354787] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f17eeb7fc57]
[strallc:2354787] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x563e6f67baef]
[strallc:2354787] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f17e5029d90]
[strallc:2354787] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f17e5029e40]
[strallc:2354787] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x563e6f67bbe5]
[strallc:2354787] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 20 03:53 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[strallc:2354794] *** Process received signal ***
[strallc:2354794] Signal: Floating point exception (8)
[strallc:2354794] Signal code: Invalid floating point operation (7)
[strallc:2354794] Failing at address: 0x7f70f8f48120
[strallc:2354794] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f70ff442520]
[strallc:2354794] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f70f8f48120]
[strallc:2354794] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f70f8ec8c1a]
[strallc:2354794] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f70f8f683e3]
[strallc:2354794] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f70f8c64a13]
[strallc:2354794] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f70f8d20ce5]
[strallc:2354794] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f70f92f02c3]
[strallc:2354794] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f70f92f97f9]
[strallc:2354794] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f70f929a628]
[strallc:2354794] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f70f929dc2d]
[strallc:2354794] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f70f929dea9]
[strallc:2354794] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f70ffb96d23]
[strallc:2354794] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7100c3148f]
[strallc:2354794] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7100c40d75]
[strallc:2354794] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f71094d5da5]
[strallc:2354794] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f71094d6285]
[strallc:2354794] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55a1be234033]
[strallc:2354794] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7100cb91cb]
[strallc:2354794] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7100cbf183]
[strallc:2354794] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7100cc1093]
[strallc:2354794] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7100cc1c57]
[strallc:2354794] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55a1be22bbef]
[strallc:2354794] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f70ff429d90]
[strallc:2354794] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f70ff429e40]
[strallc:2354794] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55a1be22bce5]
[strallc:2354794] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 20 03:53 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTachoSolverUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.1799e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.781e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000240 s
             total time spent:                                  0.000279 s

ExternalInterface:: factorize time 0.000298547
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000064 s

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

tacho:: solve time (10) = 0.000279642
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000004 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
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

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000199163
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

ExternalInterface:: analyze time 1.6338e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.222e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000108 s
             total time spent:                                  0.000109 s

ExternalInterface:: factorize time 0.000125714
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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

tacho:: solve time (10) = 0.000208768
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000011 s

results after refactoring (numeric only) matrix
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

tacho:: solve time (10) = 0.000211696
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00161 sec)

Total Time: 0.0017 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 20 03:53 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMeshMapUnitTests" start time: Nov 20 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.13e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0145 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0067 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00539 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.95e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.81e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00346 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00335 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.0033 sec)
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
 [FAILED]  (0.00122 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00359 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00351 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00131 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.0036 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.11 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.41 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[38745,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.68 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 20 03:54 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 20 03:54 MST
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
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (6e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000101 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.2e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.5e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.7e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000548 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 20 03:54 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 20 03:54 MST
