Start testing: Nov 17 03:53 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.05e-06)

Running unit tests ...

[strallc:1315330] *** Process received signal ***
[strallc:1315330] Signal: Floating point exception (8)
[strallc:1315330] Signal code: Invalid floating point operation (7)
[strallc:1315330] Failing at address: 0x7f2dde148120
[strallc:1315330] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2de3442520]
[strallc:1315330] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2dde148120]
[strallc:1315330] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2dde0c8c1a]
[strallc:1315330] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2dde1683e3]
[strallc:1315330] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2ddde64a13]
[strallc:1315330] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2dddf20ce5]
[strallc:1315330] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2dde4f02c3]
[strallc:1315330] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2dde4f97f9]
[strallc:1315330] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2dde49a628]
[strallc:1315330] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2dde49dc2d]
[strallc:1315330] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2dde49dea9]
[strallc:1315330] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2de4522d23]
[strallc:1315330] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2de45a948f]
[strallc:1315330] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2de45b8d75]
[strallc:1315330] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2decee2da5]
[strallc:1315330] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2decee3285]
[strallc:1315330] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55969057d796]
[strallc:1315330] [17] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55969057f1ad]
[strallc:1315330] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2de46b91cb]
[strallc:1315330] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2de46bf183]
[strallc:1315330] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2de46c1093]
[strallc:1315330] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2de46c1c57]
[strallc:1315330] [22] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x559690555b7f]
[strallc:1315330] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2de3429d90]
[strallc:1315330] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2de3429e40]
[strallc:1315330] [25] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x559690555c75]
[strallc:1315330] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 17 03:53 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runBLASUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.78e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.9e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000143 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.32e-06 sec)
[strallc:1315337] *** Process received signal ***
[strallc:1315337] Signal: Floating point exception (8)
[strallc:1315337] Signal code: Invalid floating point operation (7)
[strallc:1315337] Failing at address: 0x7f6847348120
[strallc:1315337] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6856a42520]
[strallc:1315337] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6847348120]
[strallc:1315337] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f68472c8c1a]
[strallc:1315337] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f68473683e3]
[strallc:1315337] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6847064a13]
[strallc:1315337] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6847120ce5]
[strallc:1315337] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f68476f02c3]
[strallc:1315337] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f68476f97f9]
[strallc:1315337] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f684769a628]
[strallc:1315337] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f684769dc2d]
[strallc:1315337] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f684769dea9]
[strallc:1315337] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6856996d23]
[strallc:1315337] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f68571c448f]
[strallc:1315337] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f68571d3d75]
[strallc:1315337] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6857d5cda5]
[strallc:1315337] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6857d5d285]
[strallc:1315337] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x563ff97ddca8]
[strallc:1315337] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6857d291cb]
[strallc:1315337] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6857d2f183]
[strallc:1315337] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6857d31093]
[strallc:1315337] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6857d31c57]
[strallc:1315337] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(main+0x4f)[0x563ff97db9af]
[strallc:1315337] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6856a29d90]
[strallc:1315337] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6856a29e40]
[strallc:1315337] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_start+0x25)[0x563ff97dbaa5]
[strallc:1315337] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 17 03:53 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroThermalUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.21e-06)

Running unit tests ...

[strallc:1315344] *** Process received signal ***
[strallc:1315344] Signal: Floating point exception (8)
[strallc:1315344] Signal code: Invalid floating point operation (7)
[strallc:1315344] Failing at address: 0x7f0b70748120
[strallc:1315344] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b75a42520]
[strallc:1315344] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0b70748120]
[strallc:1315344] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0b706c8c1a]
[strallc:1315344] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0b707683e3]
[strallc:1315344] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0b70464a13]
[strallc:1315344] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0b70520ce5]
[strallc:1315344] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0b70af02c3]
[strallc:1315344] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0b70af97f9]
[strallc:1315344] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0b70a9a628]
[strallc:1315344] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0b70a9dc2d]
[strallc:1315344] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0b70a9dea9]
[strallc:1315344] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b76596d23]
[strallc:1315344] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b76b1248f]
[strallc:1315344] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b76b21d75]
[strallc:1315344] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0b7f535da5]
[strallc:1315344] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b7f536285]
[strallc:1315344] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5650dabcf712]
[strallc:1315344] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b7f5021cb]
[strallc:1315344] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b7f508183]
[strallc:1315344] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b7f50a093]
[strallc:1315344] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b7f50ac57]
[strallc:1315344] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5650dabcd44f]
[strallc:1315344] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b75a29d90]
[strallc:1315344] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b75a29e40]
[strallc:1315344] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5650dabcd545]
[strallc:1315344] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 17 03:53 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000311 sec)
[strallc:1315351] *** Process received signal ***
[strallc:1315351] Signal: Floating point exception (8)
[strallc:1315351] Signal code: Invalid floating point operation (7)
[strallc:1315351] Failing at address: 0x7f2e51748120
[strallc:1315351] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2e56a42520]
[strallc:1315351] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2e51748120]
[strallc:1315351] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2e516c8c1a]
[strallc:1315351] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2e517683e3]
[strallc:1315351] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2e51464a13]
[strallc:1315351] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2e51520ce5]
[strallc:1315351] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2e51af02c3]
[strallc:1315351] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2e51af97f9]
[strallc:1315351] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2e51a9a628]
[strallc:1315351] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2e51a9dc2d]
[strallc:1315351] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2e51a9dea9]
[strallc:1315351] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2e57596d23]
[strallc:1315351] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2e6049e48f]
[strallc:1315351] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2e604add75]
[strallc:1315351] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2e6057eda5]
[strallc:1315351] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2e6057f285]
[strallc:1315351] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55d72e175d6e]
[strallc:1315351] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2e6054b1cb]
[strallc:1315351] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2e60551183]
[strallc:1315351] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2e60553093]
[strallc:1315351] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2e60553c57]
[strallc:1315351] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55d72e1718df]
[strallc:1315351] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2e56a29d90]
[strallc:1315351] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2e56a29e40]
[strallc:1315351] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55d72e1719d5]
[strallc:1315351] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 17 03:53 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.12e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000185 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000147 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.44e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.11e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.19e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.91e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.96e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.09e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.5e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.54e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.75e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000194 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.51e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.52e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.8e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.82e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.31e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.29e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.2e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.14e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.03e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.03e-05 sec)

Total Time: 0.00244 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 17 03:53 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000206 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.55e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000161 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00123 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000129 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00123 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000306 sec)

Total Time: 0.00355 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 17 03:53 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMaterialBasisUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.00048 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000188 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000145 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000153 sec)

Total Time: 0.00112 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 17 03:53 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runReadDataUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.31e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.87e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.94e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.25e-05 sec)
[strallc:1315379] *** Process received signal ***
[strallc:1315379] Signal: Floating point exception (8)
[strallc:1315379] Signal code: Invalid floating point operation (7)
[strallc:1315379] Failing at address: 0x7fba06548120
[strallc:1315379] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fba0b842520]
[strallc:1315379] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fba06548120]
[strallc:1315379] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fba064c8c1a]
[strallc:1315379] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fba065683e3]
[strallc:1315379] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fba06264a13]
[strallc:1315379] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fba06320ce5]
[strallc:1315379] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fba068f02c3]
[strallc:1315379] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fba068f97f9]
[strallc:1315379] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fba0689a628]
[strallc:1315379] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fba0689dc2d]
[strallc:1315379] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fba0689dea9]
[strallc:1315379] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fba0c396d23]
[strallc:1315379] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fba150ba48f]
[strallc:1315379] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fba150c9d75]
[strallc:1315379] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fba15242da5]
[strallc:1315379] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fba15243285]
[strallc:1315379] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55da24653927]
[strallc:1315379] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fba1520f1cb]
[strallc:1315379] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fba15215183]
[strallc:1315379] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fba15217093]
[strallc:1315379] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fba15217c57]
[strallc:1315379] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(main+0x4f)[0x55da2464f57f]
[strallc:1315379] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fba0b829d90]
[strallc:1315379] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fba0b829e40]
[strallc:1315379] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_start+0x25)[0x55da2464f675]
[strallc:1315379] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 17 03:53 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:1315386] *** Process received signal ***
[strallc:1315386] Signal: Floating point exception (8)
[strallc:1315386] Signal code: Invalid floating point operation (7)
[strallc:1315386] Failing at address: 0x7f6147748120
[strallc:1315386] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f614ca42520]
[strallc:1315386] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6147748120]
[strallc:1315386] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f61476c8c1a]
[strallc:1315386] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f61477683e3]
[strallc:1315386] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6147464a13]
[strallc:1315386] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6147520ce5]
[strallc:1315386] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6147af02c3]
[strallc:1315386] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6147af97f9]
[strallc:1315386] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6147a9a628]
[strallc:1315386] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6147a9dc2d]
[strallc:1315386] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6147a9dea9]
[strallc:1315386] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f614d196d23]
[strallc:1315386] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f614db2048f]
[strallc:1315386] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f614db2fd75]
[strallc:1315386] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6156461da5]
[strallc:1315386] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6156462285]
[strallc:1315386] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55bb82569b82]
[strallc:1315386] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f61563071cb]
[strallc:1315386] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f615630d183]
[strallc:1315386] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f615630f093]
[strallc:1315386] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f615630fc57]
[strallc:1315386] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55bb825673df]
[strallc:1315386] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f614ca29d90]
[strallc:1315386] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f614ca29e40]
[strallc:1315386] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55bb825674d5]
[strallc:1315386] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 17 03:53 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElementUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.28e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.9e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.74e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (4.2e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.18e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (3.02e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.21e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.57e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.18e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.74e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.73e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.93e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.32e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.29e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.00018 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000265 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.99e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.3e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.74e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (5.41e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.11e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000187 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.74e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.16e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.5e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (4.18e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (9.2e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.29e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.91e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.81e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.79e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.19e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.38e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.26e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.7e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.92e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.34e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.51e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.23e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.35e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.11e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.4e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.85e-05 sec)
[strallc:1315393] *** Process received signal ***
[strallc:1315393] Signal: Floating point exception (8)
[strallc:1315393] Signal code: Invalid floating point operation (7)
[strallc:1315393] Failing at address: 0x7fbeb8d48120
[strallc:1315393] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbec7042520]
[strallc:1315393] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbeb8d48120]
[strallc:1315393] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbeb8cc8c1a]
[strallc:1315393] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbeb8d683e3]
[strallc:1315393] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbeb8a64a13]
[strallc:1315393] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbeb8b20ce5]
[strallc:1315393] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbeb90b52c3]
[strallc:1315393] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbeb90be7f9]
[strallc:1315393] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbeb905f628]
[strallc:1315393] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbeb9062c2d]
[strallc:1315393] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbeb9062ea9]
[strallc:1315393] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbec7285d23]
[strallc:1315393] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbec77c848f]
[strallc:1315393] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbec77d7d75]
[strallc:1315393] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbec7e8dda5]
[strallc:1315393] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbec7e8e285]
[strallc:1315393] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c93d9c49a8]
[strallc:1315393] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbec7d331cb]
[strallc:1315393] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbec7d39183]
[strallc:1315393] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbec7d3b093]
[strallc:1315393] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbec7d3bc57]
[strallc:1315393] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(main+0x4f)[0x55c93d99ae9f]
[strallc:1315393] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbec7029d90]
[strallc:1315393] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbec7029e40]
[strallc:1315393] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_start+0x25)[0x55c93d99af95]
[strallc:1315393] *** End of error message ***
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
"runElementUnitTests" end time: Nov 17 03:53 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.0006 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000148 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (5.74e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.42e-05 sec)

Total Time: 0.000964 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 17 03:53 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTensorNormUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.88e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000357 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000132 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.000744 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 17 03:53 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.68e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.69e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.06e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.3e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.84e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.88e-06 sec)

Total Time: 0.000127 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 17 03:53 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermostaticUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000183 sec)
[strallc:1315421] *** Process received signal ***
[strallc:1315421] Signal: Floating point exception (8)
[strallc:1315421] Signal code: Invalid floating point operation (7)
[strallc:1315421] Failing at address: 0x7f28cf548120
[strallc:1315421] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f28d4842520]
[strallc:1315421] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f28cf548120]
[strallc:1315421] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f28cf4c8c1a]
[strallc:1315421] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f28cf5683e3]
[strallc:1315421] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f28cf264a13]
[strallc:1315421] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f28cf320ce5]
[strallc:1315421] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f28cf8f02c3]
[strallc:1315421] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f28cf8f97f9]
[strallc:1315421] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f28cf89a628]
[strallc:1315421] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f28cf89dc2d]
[strallc:1315421] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f28cf89dea9]
[strallc:1315421] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f28d5373d23]
[strallc:1315421] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f28d53e848f]
[strallc:1315421] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f28d53f7d75]
[strallc:1315421] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f28de310da5]
[strallc:1315421] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f28de311285]
[strallc:1315421] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b595d11c78]
[strallc:1315421] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f28de2dd1cb]
[strallc:1315421] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f28de2e3183]
[strallc:1315421] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f28de2e5093]
[strallc:1315421] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f28de2e5c57]
[strallc:1315421] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55b595d011ef]
[strallc:1315421] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f28d4829d90]
[strallc:1315421] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f28d4829e40]
[strallc:1315421] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55b595d012e5]
[strallc:1315421] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 17 03:53 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

[strallc:1315428] *** Process received signal ***
[strallc:1315428] Signal: Floating point exception (8)
[strallc:1315428] Signal code: Invalid floating point operation (7)
[strallc:1315428] Failing at address: 0x7f5a92548120
[strallc:1315428] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5a97842520]
[strallc:1315428] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5a92548120]
[strallc:1315428] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5a924c8c1a]
[strallc:1315428] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5a925683e3]
[strallc:1315428] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5a92264a13]
[strallc:1315428] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5a92320ce5]
[strallc:1315428] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5a928f02c3]
[strallc:1315428] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5a928f97f9]
[strallc:1315428] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5a9289a628]
[strallc:1315428] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5a9289dc2d]
[strallc:1315428] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5a9289dea9]
[strallc:1315428] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5a97eafd23]
[strallc:1315428] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5a9897848f]
[strallc:1315428] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5a98987d75]
[strallc:1315428] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5aa1216da5]
[strallc:1315428] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5aa1217285]
[strallc:1315428] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56257eee4323]
[strallc:1315428] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5a989e01cb]
[strallc:1315428] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5a989e6183]
[strallc:1315428] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5a989e8093]
[strallc:1315428] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5a989e8c57]
[strallc:1315428] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56257eed411f]
[strallc:1315428] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5a97829d90]
[strallc:1315428] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5a97829e40]
[strallc:1315428] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56257eed4215]
[strallc:1315428] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 17 03:53 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.93e-06)

Running unit tests ...

[strallc:1315435] *** Process received signal ***
[strallc:1315435] Signal: Floating point exception (8)
[strallc:1315435] Signal code: Invalid floating point operation (7)
[strallc:1315435] Failing at address: 0x7fa128348120
[strallc:1315435] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa12d642520]
[strallc:1315435] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa128348120]
[strallc:1315435] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa1282c8c1a]
[strallc:1315435] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa1283683e3]
[strallc:1315435] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa128064a13]
[strallc:1315435] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa128120ce5]
[strallc:1315435] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa1286f02c3]
[strallc:1315435] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa1286f97f9]
[strallc:1315435] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa12869a628]
[strallc:1315435] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa12869dc2d]
[strallc:1315435] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa12869dea9]
[strallc:1315435] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa12e173d23]
[strallc:1315435] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa12e1e848f]
[strallc:1315435] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa12e1f7d75]
[strallc:1315435] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa13711bda5]
[strallc:1315435] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa13711c285]
[strallc:1315435] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x558e5d9f4273]
[strallc:1315435] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa1370e81cb]
[strallc:1315435] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa1370ee183]
[strallc:1315435] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa1370f0093]
[strallc:1315435] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa1370f0c57]
[strallc:1315435] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x558e5d9df95f]
[strallc:1315435] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa12d629d90]
[strallc:1315435] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa12d629e40]
[strallc:1315435] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x558e5d9dfa55]
[strallc:1315435] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 17 03:53 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelasticUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.81e-06)

Running unit tests ...

[strallc:1315442] *** Process received signal ***
[strallc:1315442] Signal: Floating point exception (8)
[strallc:1315442] Signal code: Invalid floating point operation (7)
[strallc:1315442] Failing at address: 0x7fd2fb148120
[strallc:1315442] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd300442520]
[strallc:1315442] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd2fb148120]
[strallc:1315442] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd2fb0c8c1a]
[strallc:1315442] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd2fb1683e3]
[strallc:1315442] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd2fae64a13]
[strallc:1315442] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd2faf20ce5]
[strallc:1315442] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd2fb4f02c3]
[strallc:1315442] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd2fb4f97f9]
[strallc:1315442] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd2fb49a628]
[strallc:1315442] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd2fb49dc2d]
[strallc:1315442] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd2fb49dea9]
[strallc:1315442] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd300f73d23]
[strallc:1315442] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd300fe848f]
[strallc:1315442] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd300ff7d75]
[strallc:1315442] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fd309f0d540]
[strallc:1315442] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x558ae4765c89]
[strallc:1315442] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd309edc1cb]
[strallc:1315442] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd309ee2183]
[strallc:1315442] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd309ee4093]
[strallc:1315442] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd309ee4c57]
[strallc:1315442] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x558ae476290f]
[strallc:1315442] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd300429d90]
[strallc:1315442] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd300429e40]
[strallc:1315442] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x558ae4762a05]
[strallc:1315442] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 17 03:53 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.88e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.53e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.34e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.26e-05 sec)
[strallc:1315450] *** Process received signal ***
[strallc:1315450] Signal: Floating point exception (8)
[strallc:1315450] Signal code: Invalid floating point operation (7)
[strallc:1315450] Failing at address: 0x7f1301748120
[strallc:1315450] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1307c42520]
[strallc:1315450] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1301748120]
[strallc:1315450] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f13016c8c1a]
[strallc:1315450] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f13017683e3]
[strallc:1315450] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1301464a13]
[strallc:1315450] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1301520ce5]
[strallc:1315450] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1301af02c3]
[strallc:1315450] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1301af97f9]
[strallc:1315450] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1301a9a628]
[strallc:1315450] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1301a9dc2d]
[strallc:1315450] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1301a9dea9]
[strallc:1315450] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1308d96d23]
[strallc:1315450] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f130943948f]
[strallc:1315450] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1309448d75]
[strallc:1315450] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1311e65da5]
[strallc:1315450] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1311e66285]
[strallc:1315450] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564e7e8a9138]
[strallc:1315450] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1311d0b1cb]
[strallc:1315450] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1311d11183]
[strallc:1315450] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1311d13093]
[strallc:1315450] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1311d13c57]
[strallc:1315450] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(main+0x4f)[0x564e7e89f79f]
[strallc:1315450] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1307c29d90]
[strallc:1315450] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1307c29e40]
[strallc:1315450] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_start+0x25)[0x564e7e89f895]
[strallc:1315450] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 17 03:53 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectrostaticsUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

[strallc:1315458] *** Process received signal ***
[strallc:1315458] Signal: Floating point exception (8)
[strallc:1315458] Signal code: Invalid floating point operation (7)
[strallc:1315458] Failing at address: 0x7f55ba148120
[strallc:1315458] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f55bf442520]
[strallc:1315458] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f55ba148120]
[strallc:1315458] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f55ba0c8c1a]
[strallc:1315458] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f55ba1683e3]
[strallc:1315458] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f55b9e64a13]
[strallc:1315458] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f55b9f20ce5]
[strallc:1315458] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f55ba4f02c3]
[strallc:1315458] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f55ba4f97f9]
[strallc:1315458] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f55ba49a628]
[strallc:1315458] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f55ba49dc2d]
[strallc:1315458] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f55ba49dea9]
[strallc:1315458] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f55bff96d23]
[strallc:1315458] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f55c8ea148f]
[strallc:1315458] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f55c8eb0d75]
[strallc:1315458] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f55c8f81da5]
[strallc:1315458] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f55c8f82285]
[strallc:1315458] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56535d751748]
[strallc:1315458] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f55c8f4e1cb]
[strallc:1315458] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f55c8f54183]
[strallc:1315458] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f55c8f56093]
[strallc:1315458] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f55c8f56c57]
[strallc:1315458] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56535d74c90f]
[strallc:1315458] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f55bf429d90]
[strallc:1315458] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f55bf429e40]
[strallc:1315458] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56535d74ca05]
[strallc:1315458] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 17 03:53 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroelasticUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.2e-06)

Running unit tests ...

[strallc:1315465] *** Process received signal ***
[strallc:1315465] Signal: Floating point exception (8)
[strallc:1315465] Signal code: Invalid floating point operation (7)
[strallc:1315465] Failing at address: 0x7fe4cc548120
[strallc:1315465] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe4d1842520]
[strallc:1315465] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe4cc548120]
[strallc:1315465] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe4cc4c8c1a]
[strallc:1315465] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe4cc5683e3]
[strallc:1315465] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe4cc264a13]
[strallc:1315465] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe4cc320ce5]
[strallc:1315465] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe4cc8f02c3]
[strallc:1315465] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe4cc8f97f9]
[strallc:1315465] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe4cc89a628]
[strallc:1315465] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe4cc89dc2d]
[strallc:1315465] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe4cc89dea9]
[strallc:1315465] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe4d1eafd23]
[strallc:1315465] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe4d295848f]
[strallc:1315465] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe4d2967d75]
[strallc:1315465] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe4db203da5]
[strallc:1315465] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe4db204285]
[strallc:1315465] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x56196194fed3]
[strallc:1315465] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe4d29e01cb]
[strallc:1315465] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe4d29e6183]
[strallc:1315465] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe4d29e8093]
[strallc:1315465] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe4d29e8c57]
[strallc:1315465] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x56196194df5f]
[strallc:1315465] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe4d1829d90]
[strallc:1315465] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe4d1829e40]
[strallc:1315465] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x56196194e055]
[strallc:1315465] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 17 03:53 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:1315472] *** Process received signal ***
[strallc:1315472] Signal: Floating point exception (8)
[strallc:1315472] Signal code: Invalid floating point operation (7)
[strallc:1315472] Failing at address: 0x7f3000f48120
[strallc:1315472] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3006242520]
[strallc:1315472] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3000f48120]
[strallc:1315472] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3000ec8c1a]
[strallc:1315472] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3000f683e3]
[strallc:1315472] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3000c64a13]
[strallc:1315472] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3000d20ce5]
[strallc:1315472] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f30012f02c3]
[strallc:1315472] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f30012f97f9]
[strallc:1315472] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f300129a628]
[strallc:1315472] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f300129dc2d]
[strallc:1315472] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f300129dea9]
[strallc:1315472] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3006996d23]
[strallc:1315472] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f300734048f]
[strallc:1315472] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f300734fd75]
[strallc:1315472] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f300fc84540]
[strallc:1315472] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x560dc9c72562]
[strallc:1315472] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f300fb2c1cb]
[strallc:1315472] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f300fb32183]
[strallc:1315472] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f300fb34093]
[strallc:1315472] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f300fb34c57]
[strallc:1315472] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x560dc9c7084f]
[strallc:1315472] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3006229d90]
[strallc:1315472] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3006229e40]
[strallc:1315472] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x560dc9c70945]
[strallc:1315472] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 17 03:53 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.18e-06)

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
             time for copying A into supernodes:                0.000032 s
             time for numeric factorization:                    0.000204 s
             total time spent:                                  0.000236 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000050 s

TachoSolver: Release
====================
[Passed] (0.000768 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000191 sec)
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
             time for numeric factorization:                    0.000005 s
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
[Passed] (0.000165 sec)
[strallc:1315479] *** Process received signal ***
[strallc:1315479] Signal: Floating point exception (8)
[strallc:1315479] Signal code: Invalid floating point operation (7)
[strallc:1315479] Failing at address: 0x7f0b4e348120
[strallc:1315479] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b54442520]
[strallc:1315479] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0b4e348120]
[strallc:1315479] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0b4e2c8c1a]
[strallc:1315479] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0b4e3683e3]
[strallc:1315479] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0b4e064a13]
[strallc:1315479] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0b4e120ce5]
[strallc:1315479] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0b4e6f02c3]
[strallc:1315479] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0b4e6f97f9]
[strallc:1315479] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0b4e69a628]
[strallc:1315479] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0b4e69dc2d]
[strallc:1315479] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0b4e69dea9]
[strallc:1315479] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b55557d23]
[strallc:1315479] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b5625048f]
[strallc:1315479] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b5625fd75]
[strallc:1315479] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0b5eb78da5]
[strallc:1315479] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b5eb79285]
[strallc:1315479] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x556b04032b56]
[strallc:1315479] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b556b91cb]
[strallc:1315479] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b556bf183]
[strallc:1315479] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b556c1093]
[strallc:1315479] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b556c1c57]
[strallc:1315479] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x556b04024fff]
[strallc:1315479] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b54429d90]
[strallc:1315479] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b54429e40]
[strallc:1315479] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x556b040250f5]
[strallc:1315479] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 17 03:53 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.98e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000203 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.28e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000109 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.12e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.43e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.09e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2e-05 sec)
[strallc:1315486] *** Process received signal ***
[strallc:1315486] Signal: Floating point exception (8)
[strallc:1315486] Signal code: Invalid floating point operation (7)
[strallc:1315486] Failing at address: 0x7f822a748120
[strallc:1315486] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8230c42520]
[strallc:1315486] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f822a748120]
[strallc:1315486] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f822a6c8c1a]
[strallc:1315486] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f822a7683e3]
[strallc:1315486] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f822a464a13]
[strallc:1315486] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f822a520ce5]
[strallc:1315486] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f822aaf02c3]
[strallc:1315486] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f822aaf97f9]
[strallc:1315486] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f822aa9a628]
[strallc:1315486] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f822aa9dc2d]
[strallc:1315486] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f822aa9dea9]
[strallc:1315486] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8231d96d23]
[strallc:1315486] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f823245948f]
[strallc:1315486] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8232468d75]
[strallc:1315486] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f823ae7ada5]
[strallc:1315486] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f823ae7b285]
[strallc:1315486] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c777c5fca8]
[strallc:1315486] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f823ad201cb]
[strallc:1315486] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f823ad26183]
[strallc:1315486] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f823ad28093]
[strallc:1315486] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f823ad28c57]
[strallc:1315486] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55c777c56e1f]
[strallc:1315486] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8230c29d90]
[strallc:1315486] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8230c29e40]
[strallc:1315486] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55c777c56f15]
[strallc:1315486] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 17 03:53 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 17 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.79e-06)

Running unit tests ...

[strallc:1315493] *** Process received signal ***
[strallc:1315493] Signal: Floating point exception (8)
[strallc:1315493] Signal code: Invalid floating point operation (7)
[strallc:1315493] Failing at address: 0x7fdaee748120
[strallc:1315493] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdaf4c42520]
[strallc:1315493] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdaee748120]
[strallc:1315493] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdaee6c8c1a]
[strallc:1315493] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdaee7683e3]
[strallc:1315493] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdaee464a13]
[strallc:1315493] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdaee520ce5]
[strallc:1315493] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdaeeaf02c3]
[strallc:1315493] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdaeeaf97f9]
[strallc:1315493] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdaeea9a628]
[strallc:1315493] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdaeea9dc2d]
[strallc:1315493] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdaeea9dea9]
[strallc:1315493] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdaf5796d23]
[strallc:1315493] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdaf5d0148f]
[strallc:1315493] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdaf5d10d75]
[strallc:1315493] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdafedddda5]
[strallc:1315493] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdafedde285]
[strallc:1315493] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5626ae0b480f]
[strallc:1315493] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdaf65511cb]
[strallc:1315493] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdaf6557183]
[strallc:1315493] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdaf6559093]
[strallc:1315493] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdaf6559c57]
[strallc:1315493] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5626ae0b0d5f]
[strallc:1315493] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdaf4c29d90]
[strallc:1315493] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdaf4c29e40]
[strallc:1315493] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5626ae0b0e55]
[strallc:1315493] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 17 03:54 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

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
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000109 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000016 s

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
[Passed] (0.00852 sec)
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
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000014 s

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
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00506 sec)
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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.125029e-13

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
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
[Passed] (0.0245 sec)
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
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000012 s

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
[Passed] (0.00398 sec)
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
             total time spent:                                  0.000012 s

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
             total time spent:                                  0.000005 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.404955e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.914751e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000041 s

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
             time for numeric factorization:                    0.000033 s
             total time spent:                                  0.000040 s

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
             time for numeric factorization:                    0.000034 s
             total time spent:                                  0.000040 s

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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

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
[Passed] (0.0182 sec)

Total Time: 0.0643 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 17 03:54 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.29e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.32e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.66e-05 sec)
[strallc:1315507] *** Process received signal ***
[strallc:1315507] Signal: Floating point exception (8)
[strallc:1315507] Signal code: Invalid floating point operation (7)
[strallc:1315507] Failing at address: 0x7f9d49948120
[strallc:1315507] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9d4ec42520]
[strallc:1315507] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9d49948120]
[strallc:1315507] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9d498c8c1a]
[strallc:1315507] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9d499683e3]
[strallc:1315507] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9d49664a13]
[strallc:1315507] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9d49720ce5]
[strallc:1315507] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9d49cf02c3]
[strallc:1315507] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9d49cf97f9]
[strallc:1315507] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9d49c9a628]
[strallc:1315507] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9d49c9dc2d]
[strallc:1315507] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9d49c9dea9]
[strallc:1315507] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9d4f396d23]
[strallc:1315507] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9d4fd4048f]
[strallc:1315507] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9d4fd4fd75]
[strallc:1315507] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9d58680da5]
[strallc:1315507] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9d58681285]
[strallc:1315507] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55bcf9a7c74b]
[strallc:1315507] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9d585261cb]
[strallc:1315507] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9d5852c183]
[strallc:1315507] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9d5852e093]
[strallc:1315507] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9d5852ec57]
[strallc:1315507] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55bcf9a6c29f]
[strallc:1315507] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9d4ec29d90]
[strallc:1315507] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9d4ec29e40]
[strallc:1315507] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55bcf9a6c395]
[strallc:1315507] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 17 03:54 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

[strallc:1315514] *** Process received signal ***
[strallc:1315514] Signal: Floating point exception (8)
[strallc:1315514] Signal code: Invalid floating point operation (7)
[strallc:1315514] Failing at address: 0x7ff090d48120
[strallc:1315514] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff096042520]
[strallc:1315514] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff090d48120]
[strallc:1315514] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff090cc8c1a]
[strallc:1315514] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff090d683e3]
[strallc:1315514] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff090a64a13]
[strallc:1315514] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff090b20ce5]
[strallc:1315514] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff0910f02c3]
[strallc:1315514] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff0910f97f9]
[strallc:1315514] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff09109a628]
[strallc:1315514] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff09109dc2d]
[strallc:1315514] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff09109dea9]
[strallc:1315514] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff096b73d23]
[strallc:1315514] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff096be848f]
[strallc:1315514] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff096bf7d75]
[strallc:1315514] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff09fb15da5]
[strallc:1315514] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff09fb16285]
[strallc:1315514] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fcb85c0888]
[strallc:1315514] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff09fae21cb]
[strallc:1315514] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff09fae8183]
[strallc:1315514] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff09faea093]
[strallc:1315514] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff09faeac57]
[strallc:1315514] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55fcb85a2aef]
[strallc:1315514] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff096029d90]
[strallc:1315514] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff096029e40]
[strallc:1315514] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55fcb85a2be5]
[strallc:1315514] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 17 03:54 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.61e-06)

Running unit tests ...

[strallc:1315521] *** Process received signal ***
[strallc:1315521] Signal: Floating point exception (8)
[strallc:1315521] Signal code: Invalid floating point operation (7)
[strallc:1315521] Failing at address: 0x7f1b0e748120
[strallc:1315521] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1b14c42520]
[strallc:1315521] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1b0e748120]
[strallc:1315521] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1b0e6c8c1a]
[strallc:1315521] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1b0e7683e3]
[strallc:1315521] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1b0e464a13]
[strallc:1315521] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1b0e520ce5]
[strallc:1315521] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1b0eaf02c3]
[strallc:1315521] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1b0eaf97f9]
[strallc:1315521] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1b0ea9a628]
[strallc:1315521] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1b0ea9dc2d]
[strallc:1315521] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1b0ea9dea9]
[strallc:1315521] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1b15796d23]
[strallc:1315521] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1b1eccb48f]
[strallc:1315521] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1b1ecdad75]
[strallc:1315521] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1b1edabda5]
[strallc:1315521] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1b1edac285]
[strallc:1315521] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55a941db6033]
[strallc:1315521] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1b1ed781cb]
[strallc:1315521] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1b1ed7e183]
[strallc:1315521] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1b1ed80093]
[strallc:1315521] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1b1ed80c57]
[strallc:1315521] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55a941dadbef]
[strallc:1315521] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1b14c29d90]
[strallc:1315521] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1b14c29e40]
[strallc:1315521] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55a941dadce5]
[strallc:1315521] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 17 03:54 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTachoSolverUnitTests" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.56e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.5601e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.42e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000223 s
             total time spent:                                  0.000243 s

ExternalInterface:: factorize time 0.000263232
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000055 s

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

tacho:: solve time (10) = 0.000244244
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

tacho:: solve time (10) = 0.000181281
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

ExternalInterface:: analyze time 1.1366e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.562e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000096 s

ExternalInterface:: factorize time 0.00011153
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

tacho:: solve time (10) = 0.000167306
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

tacho:: solve time (10) = 0.000167054
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00137 sec)

Total Time: 0.00146 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 17 03:54 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMeshMapUnitTests" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.08e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0143 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00667 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00284 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00112 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00531 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (7.23e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.42e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00351 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00347 sec)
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
 [FAILED]  (0.00121 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00379 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.0035 sec)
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
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.0037 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.19 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.49 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[27601,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.75 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 17 03:54 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 17 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (8e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000104 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.8e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.2e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.5e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.4e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000554 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 17 03:54 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 17 03:54 MST
