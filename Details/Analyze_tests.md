Start testing: Nov 18 03:54 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.97e-06)

Running unit tests ...

[strallc:3023293] *** Process received signal ***
[strallc:3023293] Signal: Floating point exception (8)
[strallc:3023293] Signal code: Invalid floating point operation (7)
[strallc:3023293] Failing at address: 0x7f2040d48120
[strallc:3023293] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2046042520]
[strallc:3023293] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2040d48120]
[strallc:3023293] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2040cc8c1a]
[strallc:3023293] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2040d683e3]
[strallc:3023293] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2040a64a13]
[strallc:3023293] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2040b20ce5]
[strallc:3023293] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f20410f02c3]
[strallc:3023293] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f20410f97f9]
[strallc:3023293] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f204109a628]
[strallc:3023293] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f204109dc2d]
[strallc:3023293] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f204109dea9]
[strallc:3023293] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2046796d23]
[strallc:3023293] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f204714048f]
[strallc:3023293] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f204714fd75]
[strallc:3023293] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f204fa78da5]
[strallc:3023293] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f204fa79285]
[strallc:3023293] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x557ce852b796]
[strallc:3023293] [17] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x557ce852d1ad]
[strallc:3023293] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f204f91e1cb]
[strallc:3023293] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f204f924183]
[strallc:3023293] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f204f926093]
[strallc:3023293] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f204f926c57]
[strallc:3023293] [22] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x557ce8503b7f]
[strallc:3023293] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2046029d90]
[strallc:3023293] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2046029e40]
[strallc:3023293] [25] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x557ce8503c75]
[strallc:3023293] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 18 03:54 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runBLASUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.75e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.95e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.65e-06 sec)
[strallc:3023300] *** Process received signal ***
[strallc:3023300] Signal: Floating point exception (8)
[strallc:3023300] Signal code: Invalid floating point operation (7)
[strallc:3023300] Failing at address: 0x7f0171748120
[strallc:3023300] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0180e42520]
[strallc:3023300] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0171748120]
[strallc:3023300] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f01716c8c1a]
[strallc:3023300] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f01717683e3]
[strallc:3023300] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0171464a13]
[strallc:3023300] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0171520ce5]
[strallc:3023300] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0171af02c3]
[strallc:3023300] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0171af97f9]
[strallc:3023300] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0171a9a628]
[strallc:3023300] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0171a9dc2d]
[strallc:3023300] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0171a9dea9]
[strallc:3023300] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0181085d23]
[strallc:3023300] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f01815c848f]
[strallc:3023300] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f01815d7d75]
[strallc:3023300] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0182175da5]
[strallc:3023300] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0182176285]
[strallc:3023300] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55dc64adfca8]
[strallc:3023300] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f01821421cb]
[strallc:3023300] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0182148183]
[strallc:3023300] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f018214a093]
[strallc:3023300] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f018214ac57]
[strallc:3023300] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(main+0x4f)[0x55dc64add9af]
[strallc:3023300] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0180e29d90]
[strallc:3023300] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0180e29e40]
[strallc:3023300] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_start+0x25)[0x55dc64addaa5]
[strallc:3023300] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 18 03:54 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroThermalUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.08e-06)

Running unit tests ...

[strallc:3023307] *** Process received signal ***
[strallc:3023307] Signal: Floating point exception (8)
[strallc:3023307] Signal code: Invalid floating point operation (7)
[strallc:3023307] Failing at address: 0x7fd84ab48120
[strallc:3023307] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd84fe42520]
[strallc:3023307] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd84ab48120]
[strallc:3023307] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd84aac8c1a]
[strallc:3023307] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd84ab683e3]
[strallc:3023307] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd84a864a13]
[strallc:3023307] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd84a920ce5]
[strallc:3023307] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd84aef02c3]
[strallc:3023307] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd84aef97f9]
[strallc:3023307] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd84ae9a628]
[strallc:3023307] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd84ae9dc2d]
[strallc:3023307] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd84ae9dea9]
[strallc:3023307] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd850973d23]
[strallc:3023307] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd8509e848f]
[strallc:3023307] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd8509f7d75]
[strallc:3023307] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd859920da5]
[strallc:3023307] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd859921285]
[strallc:3023307] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x562de03cf712]
[strallc:3023307] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd8598ed1cb]
[strallc:3023307] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd8598f3183]
[strallc:3023307] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd8598f5093]
[strallc:3023307] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd8598f5c57]
[strallc:3023307] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x562de03cd44f]
[strallc:3023307] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd84fe29d90]
[strallc:3023307] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd84fe29e40]
[strallc:3023307] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x562de03cd545]
[strallc:3023307] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 18 03:54 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.12e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00033 sec)
[strallc:3023314] *** Process received signal ***
[strallc:3023314] Signal: Floating point exception (8)
[strallc:3023314] Signal code: Invalid floating point operation (7)
[strallc:3023314] Failing at address: 0x7f4711f48120
[strallc:3023314] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4717242520]
[strallc:3023314] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4711f48120]
[strallc:3023314] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4711ec8c1a]
[strallc:3023314] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4711f683e3]
[strallc:3023314] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4711c64a13]
[strallc:3023314] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4711d20ce5]
[strallc:3023314] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f47122f02c3]
[strallc:3023314] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f47122f97f9]
[strallc:3023314] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f471229a628]
[strallc:3023314] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f471229dc2d]
[strallc:3023314] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f471229dea9]
[strallc:3023314] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4717996d23]
[strallc:3023314] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f471834048f]
[strallc:3023314] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f471834fd75]
[strallc:3023314] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4720c9ada5]
[strallc:3023314] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4720c9b285]
[strallc:3023314] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x564c82b3fd6e]
[strallc:3023314] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4720b401cb]
[strallc:3023314] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4720b46183]
[strallc:3023314] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4720b48093]
[strallc:3023314] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4720b48c57]
[strallc:3023314] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x564c82b3b8df]
[strallc:3023314] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4717229d90]
[strallc:3023314] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4717229e40]
[strallc:3023314] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x564c82b3b9d5]
[strallc:3023314] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 18 03:54 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000159 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000111 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.63e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.49e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.33e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.18e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.16e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.21e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.55e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.68e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.64e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000157 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (6.04e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.51e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (5.27e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.45e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (5.43e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (5.04e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.51e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (5.01e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.94e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.86e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.85e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.81e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.79e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.84e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.8e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.83e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.81e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.79e-05 sec)

Total Time: 0.00196 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 18 03:54 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.88e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000232 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.86e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000195 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00149 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000158 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00149 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000143 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000391 sec)

Total Time: 0.0043 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 18 03:54 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMaterialBasisUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.59e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000478 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000157 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000171 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000154 sec)

Total Time: 0.00111 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 18 03:54 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runReadDataUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (9.86e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.84e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.37e-05 sec)
[strallc:3023342] *** Process received signal ***
[strallc:3023342] Signal: Floating point exception (8)
[strallc:3023342] Signal code: Invalid floating point operation (7)
[strallc:3023342] Failing at address: 0x7f6203f48120
[strallc:3023342] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6209242520]
[strallc:3023342] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6203f48120]
[strallc:3023342] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6203ec8c1a]
[strallc:3023342] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6203f683e3]
[strallc:3023342] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6203c64a13]
[strallc:3023342] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6203d20ce5]
[strallc:3023342] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f62042f02c3]
[strallc:3023342] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f62042f97f9]
[strallc:3023342] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f620429a628]
[strallc:3023342] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f620429dc2d]
[strallc:3023342] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f620429dea9]
[strallc:3023342] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6209984d23]
[strallc:3023342] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f620a30148f]
[strallc:3023342] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f620a310d75]
[strallc:3023342] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6212b12da5]
[strallc:3023342] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6212b13285]
[strallc:3023342] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55ab4a0ca927]
[strallc:3023342] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6212adf1cb]
[strallc:3023342] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6212ae5183]
[strallc:3023342] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6212ae7093]
[strallc:3023342] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6212ae7c57]
[strallc:3023342] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(main+0x4f)[0x55ab4a0c657f]
[strallc:3023342] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6209229d90]
[strallc:3023342] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6209229e40]
[strallc:3023342] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_start+0x25)[0x55ab4a0c6675]
[strallc:3023342] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 18 03:54 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

[strallc:3023349] *** Process received signal ***
[strallc:3023349] Signal: Floating point exception (8)
[strallc:3023349] Signal code: Invalid floating point operation (7)
[strallc:3023349] Failing at address: 0x7fabd3548120
[strallc:3023349] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fabd8842520]
[strallc:3023349] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fabd3548120]
[strallc:3023349] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fabd34c8c1a]
[strallc:3023349] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fabd35683e3]
[strallc:3023349] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fabd3264a13]
[strallc:3023349] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fabd3320ce5]
[strallc:3023349] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fabd38f02c3]
[strallc:3023349] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fabd38f97f9]
[strallc:3023349] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fabd389a628]
[strallc:3023349] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fabd389dc2d]
[strallc:3023349] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fabd389dea9]
[strallc:3023349] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fabd9396d23]
[strallc:3023349] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fabe229648f]
[strallc:3023349] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fabe22a5d75]
[strallc:3023349] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fabe2376da5]
[strallc:3023349] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fabe2377285]
[strallc:3023349] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55f8fd95cb82]
[strallc:3023349] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fabe23431cb]
[strallc:3023349] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fabe2349183]
[strallc:3023349] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fabe234b093]
[strallc:3023349] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fabe234bc57]
[strallc:3023349] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55f8fd95a3df]
[strallc:3023349] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fabd8829d90]
[strallc:3023349] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fabd8829e40]
[strallc:3023349] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55f8fd95a4d5]
[strallc:3023349] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 18 03:54 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElementUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.74e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (9.9e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (4.18e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.99e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.41e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (3.09e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.37e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.22e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.39e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.95e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.34e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.93e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.06e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (7.81e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000235 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000249 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2.41e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.06e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.71e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (5.01e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.97e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000184 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.55e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.04e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.48e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.28e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.78e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.52e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.96e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.72e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.96e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.17e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.29e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.52e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.72e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.88e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.34e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.47e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.21e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.25e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.99e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.94e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (0.000107 sec)
[strallc:3023356] *** Process received signal ***
[strallc:3023356] Signal: Floating point exception (8)
[strallc:3023356] Signal code: Invalid floating point operation (7)
[strallc:3023356] Failing at address: 0x7fab93b48120
[strallc:3023356] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faba2042520]
[strallc:3023356] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fab93b48120]
[strallc:3023356] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fab93ac8c1a]
[strallc:3023356] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fab93b683e3]
[strallc:3023356] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fab93864a13]
[strallc:3023356] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fab93920ce5]
[strallc:3023356] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fab93ef02c3]
[strallc:3023356] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fab93ef97f9]
[strallc:3023356] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fab93e9a628]
[strallc:3023356] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fab93e9dc2d]
[strallc:3023356] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fab93e9dea9]
[strallc:3023356] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7faba2270d23]
[strallc:3023356] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faba270148f]
[strallc:3023356] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7faba2710d75]
[strallc:3023356] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7faba2dc9da5]
[strallc:3023356] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faba2dca285]
[strallc:3023356] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e734a569a8]
[strallc:3023356] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faba2c6f1cb]
[strallc:3023356] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faba2c75183]
[strallc:3023356] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7faba2c77093]
[strallc:3023356] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faba2c77c57]
[strallc:3023356] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(main+0x4f)[0x55e734a2ce9f]
[strallc:3023356] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faba2029d90]
[strallc:3023356] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faba2029e40]
[strallc:3023356] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_start+0x25)[0x55e734a2cf95]
[strallc:3023356] *** End of error message ***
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
"runElementUnitTests" end time: Nov 18 03:54 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000693 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000168 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.53e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.66e-05 sec)

Total Time: 0.00109 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 18 03:54 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTensorNormUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.35e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000376 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000132 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.000761 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 18 03:54 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.81e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.2e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.33e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.5e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.41e-06 sec)

Total Time: 0.000122 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 18 03:54 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermostaticUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.88e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000191 sec)
[strallc:3023384] *** Process received signal ***
[strallc:3023384] Signal: Floating point exception (8)
[strallc:3023384] Signal code: Invalid floating point operation (7)
[strallc:3023384] Failing at address: 0x7f97a5d48120
[strallc:3023384] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f97ab042520]
[strallc:3023384] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f97a5d48120]
[strallc:3023384] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f97a5cc8c1a]
[strallc:3023384] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f97a5d683e3]
[strallc:3023384] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f97a5a64a13]
[strallc:3023384] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f97a5b20ce5]
[strallc:3023384] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f97a60f02c3]
[strallc:3023384] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f97a60f97f9]
[strallc:3023384] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f97a609a628]
[strallc:3023384] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f97a609dc2d]
[strallc:3023384] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f97a609dea9]
[strallc:3023384] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f97ab796d23]
[strallc:3023384] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f97ac12048f]
[strallc:3023384] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f97ac12fd75]
[strallc:3023384] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f97b4a5fda5]
[strallc:3023384] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97b4a60285]
[strallc:3023384] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55afc02fac78]
[strallc:3023384] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f97b49051cb]
[strallc:3023384] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f97b490b183]
[strallc:3023384] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f97b490d093]
[strallc:3023384] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f97b490dc57]
[strallc:3023384] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55afc02ea1ef]
[strallc:3023384] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f97ab029d90]
[strallc:3023384] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f97ab029e40]
[strallc:3023384] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55afc02ea2e5]
[strallc:3023384] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 18 03:54 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.87e-06)

Running unit tests ...

[strallc:3023391] *** Process received signal ***
[strallc:3023391] Signal: Floating point exception (8)
[strallc:3023391] Signal code: Invalid floating point operation (7)
[strallc:3023391] Failing at address: 0x7fd362348120
[strallc:3023391] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd367642520]
[strallc:3023391] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd362348120]
[strallc:3023391] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd3622c8c1a]
[strallc:3023391] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd3623683e3]
[strallc:3023391] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd362064a13]
[strallc:3023391] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd362120ce5]
[strallc:3023391] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd3626f02c3]
[strallc:3023391] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd3626f97f9]
[strallc:3023391] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd36269a628]
[strallc:3023391] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd36269dc2d]
[strallc:3023391] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd36269dea9]
[strallc:3023391] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd368727d23]
[strallc:3023391] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd3687a948f]
[strallc:3023391] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd3687b8d75]
[strallc:3023391] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd3710e7da5]
[strallc:3023391] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd3710e8285]
[strallc:3023391] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x560488d90323]
[strallc:3023391] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd3688b91cb]
[strallc:3023391] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd3688bf183]
[strallc:3023391] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd3688c1093]
[strallc:3023391] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd3688c1c57]
[strallc:3023391] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(main+0x4f)[0x560488d8011f]
[strallc:3023391] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd367629d90]
[strallc:3023391] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd367629e40]
[strallc:3023391] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_start+0x25)[0x560488d80215]
[strallc:3023391] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 18 03:54 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.43e-06)

Running unit tests ...

[strallc:3023398] *** Process received signal ***
[strallc:3023398] Signal: Floating point exception (8)
[strallc:3023398] Signal code: Invalid floating point operation (7)
[strallc:3023398] Failing at address: 0x7f32b3948120
[strallc:3023398] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f32b8c42520]
[strallc:3023398] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f32b3948120]
[strallc:3023398] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f32b38c8c1a]
[strallc:3023398] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f32b39683e3]
[strallc:3023398] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f32b3664a13]
[strallc:3023398] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f32b3720ce5]
[strallc:3023398] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f32b3cf02c3]
[strallc:3023398] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f32b3cf97f9]
[strallc:3023398] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f32b3c9a628]
[strallc:3023398] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f32b3c9dc2d]
[strallc:3023398] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f32b3c9dea9]
[strallc:3023398] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f32b9796d23]
[strallc:3023398] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f32b9d3248f]
[strallc:3023398] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f32b9d41d75]
[strallc:3023398] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f32c2771da5]
[strallc:3023398] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f32c2772285]
[strallc:3023398] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557fcdaae273]
[strallc:3023398] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f32c273e1cb]
[strallc:3023398] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f32c2744183]
[strallc:3023398] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f32c2746093]
[strallc:3023398] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f32c2746c57]
[strallc:3023398] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x557fcda9995f]
[strallc:3023398] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f32b8c29d90]
[strallc:3023398] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f32b8c29e40]
[strallc:3023398] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x557fcda99a55]
[strallc:3023398] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 18 03:54 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelasticUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:3023405] *** Process received signal ***
[strallc:3023405] Signal: Floating point exception (8)
[strallc:3023405] Signal code: Invalid floating point operation (7)
[strallc:3023405] Failing at address: 0x7f4221148120
[strallc:3023405] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4226442520]
[strallc:3023405] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4221148120]
[strallc:3023405] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f42210c8c1a]
[strallc:3023405] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f42211683e3]
[strallc:3023405] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4220e64a13]
[strallc:3023405] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4220f20ce5]
[strallc:3023405] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f42214f02c3]
[strallc:3023405] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f42214f97f9]
[strallc:3023405] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f422149a628]
[strallc:3023405] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f422149dc2d]
[strallc:3023405] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f422149dea9]
[strallc:3023405] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4226f96d23]
[strallc:3023405] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f422753248f]
[strallc:3023405] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4227541d75]
[strallc:3023405] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f422ff53540]
[strallc:3023405] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x562fcc66cc89]
[strallc:3023405] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f422ff221cb]
[strallc:3023405] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f422ff28183]
[strallc:3023405] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f422ff2a093]
[strallc:3023405] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f422ff2ac57]
[strallc:3023405] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x562fcc66990f]
[strallc:3023405] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4226429d90]
[strallc:3023405] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4226429e40]
[strallc:3023405] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x562fcc669a05]
[strallc:3023405] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 18 03:54 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.19e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.42e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (1.71e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.71e-05 sec)
[strallc:3023412] *** Process received signal ***
[strallc:3023412] Signal: Floating point exception (8)
[strallc:3023412] Signal code: Invalid floating point operation (7)
[strallc:3023412] Failing at address: 0x7f4814548120
[strallc:3023412] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f481aa42520]
[strallc:3023412] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4814548120]
[strallc:3023412] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f48144c8c1a]
[strallc:3023412] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f48145683e3]
[strallc:3023412] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4814264a13]
[strallc:3023412] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4814320ce5]
[strallc:3023412] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f48148f02c3]
[strallc:3023412] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f48148f97f9]
[strallc:3023412] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f481489a628]
[strallc:3023412] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f481489dc2d]
[strallc:3023412] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f481489dea9]
[strallc:3023412] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f481b196d23]
[strallc:3023412] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f481c24d48f]
[strallc:3023412] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f481c25cd75]
[strallc:3023412] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4824adfda5]
[strallc:3023412] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4824ae0285]
[strallc:3023412] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f9f8e21138]
[strallc:3023412] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f481c2b91cb]
[strallc:3023412] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f481c2bf183]
[strallc:3023412] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f481c2c1093]
[strallc:3023412] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f481c2c1c57]
[strallc:3023412] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f9f8e1779f]
[strallc:3023412] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f481aa29d90]
[strallc:3023412] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f481aa29e40]
[strallc:3023412] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f9f8e17895]
[strallc:3023412] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 18 03:54 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectrostaticsUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

[strallc:3023419] *** Process received signal ***
[strallc:3023419] Signal: Floating point exception (8)
[strallc:3023419] Signal code: Invalid floating point operation (7)
[strallc:3023419] Failing at address: 0x7f7d7dd48120
[strallc:3023419] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7d83042520]
[strallc:3023419] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7d7dd48120]
[strallc:3023419] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7d7dcc8c1a]
[strallc:3023419] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7d7dd683e3]
[strallc:3023419] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7d7da64a13]
[strallc:3023419] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7d7db20ce5]
[strallc:3023419] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7d7e0f02c3]
[strallc:3023419] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7d7e0f97f9]
[strallc:3023419] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7d7e09a628]
[strallc:3023419] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7d7e09dc2d]
[strallc:3023419] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7d7e09dea9]
[strallc:3023419] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7d836afd23]
[strallc:3023419] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7d8417848f]
[strallc:3023419] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7d84187d75]
[strallc:3023419] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7d8ca0fda5]
[strallc:3023419] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7d8ca10285]
[strallc:3023419] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ed7eb76748]
[strallc:3023419] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7d841e01cb]
[strallc:3023419] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7d841e6183]
[strallc:3023419] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7d841e8093]
[strallc:3023419] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7d841e8c57]
[strallc:3023419] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55ed7eb7190f]
[strallc:3023419] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7d83029d90]
[strallc:3023419] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7d83029e40]
[strallc:3023419] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55ed7eb71a05]
[strallc:3023419] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 18 03:54 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroelasticUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.27e-06)

Running unit tests ...

[strallc:3023426] *** Process received signal ***
[strallc:3023426] Signal: Floating point exception (8)
[strallc:3023426] Signal code: Invalid floating point operation (7)
[strallc:3023426] Failing at address: 0x7f4e83148120
[strallc:3023426] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4e88442520]
[strallc:3023426] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4e83148120]
[strallc:3023426] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4e830c8c1a]
[strallc:3023426] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4e831683e3]
[strallc:3023426] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4e82e64a13]
[strallc:3023426] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4e82f20ce5]
[strallc:3023426] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4e834f02c3]
[strallc:3023426] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4e834f97f9]
[strallc:3023426] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4e8349a628]
[strallc:3023426] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4e8349dc2d]
[strallc:3023426] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4e8349dea9]
[strallc:3023426] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4e88f73d23]
[strallc:3023426] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4e88fe848f]
[strallc:3023426] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4e88ff7d75]
[strallc:3023426] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4e91f2ada5]
[strallc:3023426] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4e91f2b285]
[strallc:3023426] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x56435eb76ed3]
[strallc:3023426] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4e91ef71cb]
[strallc:3023426] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4e91efd183]
[strallc:3023426] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4e91eff093]
[strallc:3023426] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4e91effc57]
[strallc:3023426] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x56435eb74f5f]
[strallc:3023426] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4e88429d90]
[strallc:3023426] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4e88429e40]
[strallc:3023426] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x56435eb75055]
[strallc:3023426] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 18 03:54 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

[strallc:3023433] *** Process received signal ***
[strallc:3023433] Signal: Floating point exception (8)
[strallc:3023433] Signal code: Invalid floating point operation (7)
[strallc:3023433] Failing at address: 0x7ff2dcb48120
[strallc:3023433] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff2e1e42520]
[strallc:3023433] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff2dcb48120]
[strallc:3023433] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff2dcac8c1a]
[strallc:3023433] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff2dcb683e3]
[strallc:3023433] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff2dc864a13]
[strallc:3023433] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff2dc920ce5]
[strallc:3023433] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff2dcef02c3]
[strallc:3023433] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff2dcef97f9]
[strallc:3023433] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff2dce9a628]
[strallc:3023433] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff2dce9dc2d]
[strallc:3023433] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff2dce9dea9]
[strallc:3023433] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff2e2596d23]
[strallc:3023433] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff2e2f1c48f]
[strallc:3023433] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff2e2f2bd75]
[strallc:3023433] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7ff2eb854540]
[strallc:3023433] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55e7f5606562]
[strallc:3023433] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff2eb6fc1cb]
[strallc:3023433] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff2eb702183]
[strallc:3023433] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff2eb704093]
[strallc:3023433] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff2eb704c57]
[strallc:3023433] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55e7f560484f]
[strallc:3023433] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff2e1e29d90]
[strallc:3023433] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff2e1e29e40]
[strallc:3023433] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55e7f5604945]
[strallc:3023433] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 18 03:54 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.1e-06)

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
             time for numeric factorization:                    0.000199 s
             total time spent:                                  0.000231 s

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
[Passed] (0.000774 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000192 sec)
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
[Passed] (0.00016 sec)
[strallc:3023440] *** Process received signal ***
[strallc:3023440] Signal: Floating point exception (8)
[strallc:3023440] Signal code: Invalid floating point operation (7)
[strallc:3023440] Failing at address: 0x7fcf8c548120
[strallc:3023440] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcf92642520]
[strallc:3023440] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcf8c548120]
[strallc:3023440] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcf8c4c8c1a]
[strallc:3023440] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcf8c5683e3]
[strallc:3023440] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcf8c264a13]
[strallc:3023440] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcf8c320ce5]
[strallc:3023440] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcf8c8f02c3]
[strallc:3023440] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcf8c8f97f9]
[strallc:3023440] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcf8c89a628]
[strallc:3023440] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcf8c89dc2d]
[strallc:3023440] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcf8c89dea9]
[strallc:3023440] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcf93714d23]
[strallc:3023440] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcf9378948f]
[strallc:3023440] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcf93798d75]
[strallc:3023440] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcf9cd2bda5]
[strallc:3023440] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcf9cd2c285]
[strallc:3023440] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x563f96459b56]
[strallc:3023440] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcf938b91cb]
[strallc:3023440] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcf938bf183]
[strallc:3023440] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcf938c1093]
[strallc:3023440] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcf938c1c57]
[strallc:3023440] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x563f9644bfff]
[strallc:3023440] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcf92629d90]
[strallc:3023440] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcf92629e40]
[strallc:3023440] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x563f9644c0f5]
[strallc:3023440] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 18 03:54 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.17e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000211 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.78e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000114 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.46e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.59e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.23e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.22e-05 sec)
[strallc:3023447] *** Process received signal ***
[strallc:3023447] Signal: Floating point exception (8)
[strallc:3023447] Signal code: Invalid floating point operation (7)
[strallc:3023447] Failing at address: 0x7f3717b48120
[strallc:3023447] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f371e042520]
[strallc:3023447] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3717b48120]
[strallc:3023447] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3717ac8c1a]
[strallc:3023447] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3717b683e3]
[strallc:3023447] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3717864a13]
[strallc:3023447] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3717920ce5]
[strallc:3023447] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3717ef02c3]
[strallc:3023447] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3717ef97f9]
[strallc:3023447] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3717e9a628]
[strallc:3023447] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3717e9dc2d]
[strallc:3023447] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3717e9dea9]
[strallc:3023447] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f371eb96d23]
[strallc:3023447] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f371f81948f]
[strallc:3023447] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f371f828d75]
[strallc:3023447] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3728166da5]
[strallc:3023447] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3728167285]
[strallc:3023447] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55cde67eeca8]
[strallc:3023447] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f37281331cb]
[strallc:3023447] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3728139183]
[strallc:3023447] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f372813b093]
[strallc:3023447] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f372813bc57]
[strallc:3023447] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55cde67e5e1f]
[strallc:3023447] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f371e029d90]
[strallc:3023447] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f371e029e40]
[strallc:3023447] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55cde67e5f15]
[strallc:3023447] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 18 03:54 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:3023454] *** Process received signal ***
[strallc:3023454] Signal: Floating point exception (8)
[strallc:3023454] Signal code: Invalid floating point operation (7)
[strallc:3023454] Failing at address: 0x7fc55eb48120
[strallc:3023454] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc565042520]
[strallc:3023454] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc55eb48120]
[strallc:3023454] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc55eac8c1a]
[strallc:3023454] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc55eb683e3]
[strallc:3023454] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc55e864a13]
[strallc:3023454] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc55e920ce5]
[strallc:3023454] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc55eef02c3]
[strallc:3023454] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc55eef97f9]
[strallc:3023454] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc55ee9a628]
[strallc:3023454] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc55ee9dc2d]
[strallc:3023454] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc55ee9dea9]
[strallc:3023454] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc565b96d23]
[strallc:3023454] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc56682148f]
[strallc:3023454] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc566830d75]
[strallc:3023454] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc56f1f9da5]
[strallc:3023454] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc56f1fa285]
[strallc:3023454] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5652136e580f]
[strallc:3023454] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc5669511cb]
[strallc:3023454] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc566957183]
[strallc:3023454] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc566959093]
[strallc:3023454] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc566959c57]
[strallc:3023454] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5652136e1d5f]
[strallc:3023454] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc565029d90]
[strallc:3023454] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc565029e40]
[strallc:3023454] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5652136e1e55]
[strallc:3023454] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 18 03:54 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.61e-06)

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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000107 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000056 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000011 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00911 sec)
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
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000015 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000014 s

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
[Passed] (0.00534 sec)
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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.300279e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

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
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.125029e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.538936e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
[Passed] (0.0239 sec)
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
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00395 sec)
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
             time for numeric solve:                            0.000004 s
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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.537313e-12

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
[Passed] (0.0181 sec)

Total Time: 0.0645 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 18 03:54 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.45e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.66e-05 sec)
[strallc:3023468] *** Process received signal ***
[strallc:3023468] Signal: Floating point exception (8)
[strallc:3023468] Signal code: Invalid floating point operation (7)
[strallc:3023468] Failing at address: 0x7f7299548120
[strallc:3023468] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f729e842520]
[strallc:3023468] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7299548120]
[strallc:3023468] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f72994c8c1a]
[strallc:3023468] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f72995683e3]
[strallc:3023468] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7299264a13]
[strallc:3023468] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7299320ce5]
[strallc:3023468] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f72998f02c3]
[strallc:3023468] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f72998f97f9]
[strallc:3023468] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f729989a628]
[strallc:3023468] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f729989dc2d]
[strallc:3023468] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f729989dea9]
[strallc:3023468] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f729f396d23]
[strallc:3023468] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f729f93248f]
[strallc:3023468] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f729f941d75]
[strallc:3023468] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f72a835bda5]
[strallc:3023468] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f72a835c285]
[strallc:3023468] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x561e9246a74b]
[strallc:3023468] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f72a83281cb]
[strallc:3023468] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f72a832e183]
[strallc:3023468] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f72a8330093]
[strallc:3023468] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f72a8330c57]
[strallc:3023468] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x561e9245a29f]
[strallc:3023468] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f729e829d90]
[strallc:3023468] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f729e829e40]
[strallc:3023468] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x561e9245a395]
[strallc:3023468] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 18 03:54 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

[strallc:3023475] *** Process received signal ***
[strallc:3023475] Signal: Floating point exception (8)
[strallc:3023475] Signal code: Invalid floating point operation (7)
[strallc:3023475] Failing at address: 0x7f2006148120
[strallc:3023475] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f200b442520]
[strallc:3023475] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2006148120]
[strallc:3023475] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f20060c8c1a]
[strallc:3023475] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f20061683e3]
[strallc:3023475] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2005e64a13]
[strallc:3023475] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2005f20ce5]
[strallc:3023475] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f20064f02c3]
[strallc:3023475] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f20064f97f9]
[strallc:3023475] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f200649a628]
[strallc:3023475] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f200649dc2d]
[strallc:3023475] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f200649dea9]
[strallc:3023475] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f200c514d23]
[strallc:3023475] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f200c59b48f]
[strallc:3023475] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f200c5aad75]
[strallc:3023475] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2014fbada5]
[strallc:3023475] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2014fbb285]
[strallc:3023475] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55783b7dc888]
[strallc:3023475] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2014f871cb]
[strallc:3023475] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2014f8d183]
[strallc:3023475] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2014f8f093]
[strallc:3023475] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2014f8fc57]
[strallc:3023475] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55783b7beaef]
[strallc:3023475] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f200b429d90]
[strallc:3023475] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f200b429e40]
[strallc:3023475] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55783b7bebe5]
[strallc:3023475] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 18 03:54 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

[strallc:3023482] *** Process received signal ***
[strallc:3023482] Signal: Floating point exception (8)
[strallc:3023482] Signal code: Invalid floating point operation (7)
[strallc:3023482] Failing at address: 0x7f4454548120
[strallc:3023482] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f445aa42520]
[strallc:3023482] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4454548120]
[strallc:3023482] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f44544c8c1a]
[strallc:3023482] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f44545683e3]
[strallc:3023482] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4454264a13]
[strallc:3023482] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4454320ce5]
[strallc:3023482] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f44548f02c3]
[strallc:3023482] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f44548f97f9]
[strallc:3023482] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f445489a628]
[strallc:3023482] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f445489dc2d]
[strallc:3023482] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f445489dea9]
[strallc:3023482] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f445b596d23]
[strallc:3023482] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4464ab848f]
[strallc:3023482] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4464ac7d75]
[strallc:3023482] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4464b98da5]
[strallc:3023482] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4464b99285]
[strallc:3023482] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x564c5c567033]
[strallc:3023482] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4464b651cb]
[strallc:3023482] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4464b6b183]
[strallc:3023482] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4464b6d093]
[strallc:3023482] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4464b6dc57]
[strallc:3023482] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x564c5c55ebef]
[strallc:3023482] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f445aa29d90]
[strallc:3023482] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f445aa29e40]
[strallc:3023482] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x564c5c55ece5]
[strallc:3023482] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 18 03:54 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTachoSolverUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.22e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.9876e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.1298e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000224 s
             total time spent:                                  0.000247 s

ExternalInterface:: factorize time 0.000267617
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000052 s
             total time spent:                                  0.000058 s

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

tacho:: solve time (10) = 0.000271015
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000003 s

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

tacho:: solve time (10) = 0.000190349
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

ExternalInterface:: analyze time 1.4641e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 4.525e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000105 s
             total time spent:                                  0.000106 s

ExternalInterface:: factorize time 0.000126488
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

tacho:: solve time (10) = 0.000209507
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000010 s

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

tacho:: solve time (10) = 0.000192592
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00153 sec)

Total Time: 0.00163 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 18 03:54 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMeshMapUnitTests" start time: Nov 18 03:54 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.87e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0146 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00672 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00287 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00528 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (7.57e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.35e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00347 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00355 sec)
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
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00372 sec)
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
 [FAILED]  (0.00132 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00371 sec)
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

  Process name: [[23460,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.67 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 18 03:55 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 18 03:55 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (5e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000126 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000678 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 18 03:55 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 18 03:55 MST
