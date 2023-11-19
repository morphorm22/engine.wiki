Start testing: Nov 19 03:52 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 19 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.08e-06)

Running unit tests ...

[strallc:571267] *** Process received signal ***
[strallc:571267] Signal: Floating point exception (8)
[strallc:571267] Signal code: Invalid floating point operation (7)
[strallc:571267] Failing at address: 0x7f1155b48120
[strallc:571267] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f115ae42520]
[strallc:571267] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1155b48120]
[strallc:571267] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1155ac8c1a]
[strallc:571267] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1155b683e3]
[strallc:571267] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1155864a13]
[strallc:571267] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1155920ce5]
[strallc:571267] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1155ef02c3]
[strallc:571267] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1155ef97f9]
[strallc:571267] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1155e9a628]
[strallc:571267] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1155e9dc2d]
[strallc:571267] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1155e9dea9]
[strallc:571267] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f115b596d23]
[strallc:571267] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f115bf2048f]
[strallc:571267] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f115bf2fd75]
[strallc:571267] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f116485bda5]
[strallc:571267] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f116485c285]
[strallc:571267] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x56170e9bf796]
[strallc:571267] [17] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x56170e9c11ad]
[strallc:571267] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f11647011cb]
[strallc:571267] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1164707183]
[strallc:571267] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1164709093]
[strallc:571267] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1164709c57]
[strallc:571267] [22] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x56170e997b7f]
[strallc:571267] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f115ae29d90]
[strallc:571267] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f115ae29e40]
[strallc:571267] [25] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x56170e997c75]
[strallc:571267] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 19 03:53 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runBLASUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.18e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.71e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000131 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.11e-06 sec)
[strallc:571274] *** Process received signal ***
[strallc:571274] Signal: Floating point exception (8)
[strallc:571274] Signal code: Invalid floating point operation (7)
[strallc:571274] Failing at address: 0x7fad69948120
[strallc:571274] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fad79042520]
[strallc:571274] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fad69948120]
[strallc:571274] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fad698c8c1a]
[strallc:571274] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fad699683e3]
[strallc:571274] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fad69664a13]
[strallc:571274] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fad69720ce5]
[strallc:571274] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fad69cf02c3]
[strallc:571274] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fad69cf97f9]
[strallc:571274] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fad69c9a628]
[strallc:571274] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fad69c9dc2d]
[strallc:571274] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fad69c9dea9]
[strallc:571274] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fad79670d23]
[strallc:571274] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fad79be948f]
[strallc:571274] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fad79bf8d75]
[strallc:571274] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fad7a482da5]
[strallc:571274] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fad7a483285]
[strallc:571274] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x563e1bd0bca8]
[strallc:571274] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fad79de01cb]
[strallc:571274] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fad79de6183]
[strallc:571274] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fad79de8093]
[strallc:571274] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fad79de8c57]
[strallc:571274] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(main+0x4f)[0x563e1bd099af]
[strallc:571274] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fad79029d90]
[strallc:571274] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fad79029e40]
[strallc:571274] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BLASUnitTests(_start+0x25)[0x563e1bd09aa5]
[strallc:571274] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 19 03:53 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroThermalUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.03e-06)

Running unit tests ...

[strallc:571281] *** Process received signal ***
[strallc:571281] Signal: Floating point exception (8)
[strallc:571281] Signal code: Invalid floating point operation (7)
[strallc:571281] Failing at address: 0x7fe371948120
[strallc:571281] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe376c42520]
[strallc:571281] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe371948120]
[strallc:571281] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe3718c8c1a]
[strallc:571281] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe3719683e3]
[strallc:571281] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe371664a13]
[strallc:571281] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe371720ce5]
[strallc:571281] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe371cf02c3]
[strallc:571281] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe371cf97f9]
[strallc:571281] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe371c9a628]
[strallc:571281] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe371c9dc2d]
[strallc:571281] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe371c9dea9]
[strallc:571281] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe377796d23]
[strallc:571281] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe3806c748f]
[strallc:571281] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe3806d6d75]
[strallc:571281] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe3807a7da5]
[strallc:571281] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe3807a8285]
[strallc:571281] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55e887041712]
[strallc:571281] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe3807741cb]
[strallc:571281] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe38077a183]
[strallc:571281] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe38077c093]
[strallc:571281] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe38077cc57]
[strallc:571281] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55e88703f44f]
[strallc:571281] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe376c29d90]
[strallc:571281] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe376c29e40]
[strallc:571281] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55e88703f545]
[strallc:571281] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 19 03:53 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.02e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000321 sec)
[strallc:571288] *** Process received signal ***
[strallc:571288] Signal: Floating point exception (8)
[strallc:571288] Signal code: Invalid floating point operation (7)
[strallc:571288] Failing at address: 0x7fc65d348120
[strallc:571288] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc662642520]
[strallc:571288] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc65d348120]
[strallc:571288] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc65d2c8c1a]
[strallc:571288] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc65d3683e3]
[strallc:571288] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc65d064a13]
[strallc:571288] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc65d120ce5]
[strallc:571288] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc65d6f02c3]
[strallc:571288] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc65d6f97f9]
[strallc:571288] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc65d69a628]
[strallc:571288] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc65d69dc2d]
[strallc:571288] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc65d69dea9]
[strallc:571288] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc662d96d23]
[strallc:571288] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc66374048f]
[strallc:571288] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc66374fd75]
[strallc:571288] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc66c07eda5]
[strallc:571288] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc66c07f285]
[strallc:571288] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x556d91218d6e]
[strallc:571288] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc66bf241cb]
[strallc:571288] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc66bf2a183]
[strallc:571288] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc66bf2c093]
[strallc:571288] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc66bf2cc57]
[strallc:571288] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x556d912148df]
[strallc:571288] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc662629d90]
[strallc:571288] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc662629e40]
[strallc:571288] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x556d912149d5]
[strallc:571288] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 19 03:53 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.94e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000175 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000133 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.31e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.66e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.24e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.99e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.02e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.08e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.06e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.56e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (6.03e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000197 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.51e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.91e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.65e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.87e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.37e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.91e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.38e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.24e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.18e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.09e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.11e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)

Total Time: 0.00241 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 19 03:53 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000232 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.91e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.0002 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00152 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000163 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.0015 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000148 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000372 sec)

Total Time: 0.00433 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 19 03:53 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMaterialBasisUnitTests" start time: Nov 19 03:53 MST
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

[Passed] (0.00046 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000158 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000153 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000198 sec)

Total Time: 0.00112 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 19 03:53 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runReadDataUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.39e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.7e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.39e-05 sec)
[strallc:571316] *** Process received signal ***
[strallc:571316] Signal: Floating point exception (8)
[strallc:571316] Signal code: Invalid floating point operation (7)
[strallc:571316] Failing at address: 0x7f1841148120
[strallc:571316] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1846642520]
[strallc:571316] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1841148120]
[strallc:571316] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f18410c8c1a]
[strallc:571316] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f18411683e3]
[strallc:571316] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1840e64a13]
[strallc:571316] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1840f20ce5]
[strallc:571316] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f18414f02c3]
[strallc:571316] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f18414f97f9]
[strallc:571316] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f184149a628]
[strallc:571316] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f184149dc2d]
[strallc:571316] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f184149dea9]
[strallc:571316] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1846cafd23]
[strallc:571316] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f184775848f]
[strallc:571316] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1847767d75]
[strallc:571316] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f184fed0da5]
[strallc:571316] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f184fed1285]
[strallc:571316] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55a4e6577927]
[strallc:571316] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f18477e01cb]
[strallc:571316] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f18477e6183]
[strallc:571316] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f18477e8093]
[strallc:571316] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f18477e8c57]
[strallc:571316] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(main+0x4f)[0x55a4e657357f]
[strallc:571316] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1846629d90]
[strallc:571316] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1846629e40]
[strallc:571316] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ReadDataUnitTests(_start+0x25)[0x55a4e6573675]
[strallc:571316] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 19 03:53 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-06)

Running unit tests ...

[strallc:571323] *** Process received signal ***
[strallc:571323] Signal: Floating point exception (8)
[strallc:571323] Signal code: Invalid floating point operation (7)
[strallc:571323] Failing at address: 0x7f695f148120
[strallc:571323] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6964442520]
[strallc:571323] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f695f148120]
[strallc:571323] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f695f0c8c1a]
[strallc:571323] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f695f1683e3]
[strallc:571323] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f695ee64a13]
[strallc:571323] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f695ef20ce5]
[strallc:571323] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f695f4f02c3]
[strallc:571323] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f695f4f97f9]
[strallc:571323] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f695f49a628]
[strallc:571323] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f695f49dc2d]
[strallc:571323] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f695f49dea9]
[strallc:571323] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6964b96d23]
[strallc:571323] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f696552048f]
[strallc:571323] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f696552fd75]
[strallc:571323] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f696de60da5]
[strallc:571323] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f696de61285]
[strallc:571323] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x559fc58fbb82]
[strallc:571323] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f696dd061cb]
[strallc:571323] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f696dd0c183]
[strallc:571323] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f696dd0e093]
[strallc:571323] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f696dd0ec57]
[strallc:571323] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x559fc58f93df]
[strallc:571323] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6964429d90]
[strallc:571323] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6964429e40]
[strallc:571323] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x559fc58f94d5]
[strallc:571323] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 19 03:53 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElementUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.39e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.38e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.84e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.09e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.72e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.81e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.66e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (7.59e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.47e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (1.98e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.3e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.7e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.14e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000164 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000162 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.34e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.82e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.75e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.34e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.69e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000119 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (4.94e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.01e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.42e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.22e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (5.88e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (2.86e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.34e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (1.77e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.88e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (7.64e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (2.85e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.13e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.71e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (3.28e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (8.37e-06 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (2.33e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (1.88e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.42e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (1.9e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (4.9e-05 sec)
[strallc:571330] *** Process received signal ***
[strallc:571330] Signal: Floating point exception (8)
[strallc:571330] Signal code: Invalid floating point operation (7)
[strallc:571330] Failing at address: 0x7f2bec948120
[strallc:571330] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2bfae42520]
[strallc:571330] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2bec948120]
[strallc:571330] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2bec8c8c1a]
[strallc:571330] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2bec9683e3]
[strallc:571330] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2bec664a13]
[strallc:571330] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2bec720ce5]
[strallc:571330] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2beccf02c3]
[strallc:571330] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2beccf97f9]
[strallc:571330] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2becc9a628]
[strallc:571330] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2becc9dc2d]
[strallc:571330] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2becc9dea9]
[strallc:571330] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2bfb070d23]
[strallc:571330] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2bfb4e148f]
[strallc:571330] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2bfb4f0d75]
[strallc:571330] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2bfbb9dda5]
[strallc:571330] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2bfbb9e285]
[strallc:571330] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5614bdca19a8]
[strallc:571330] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2bfba431cb]
[strallc:571330] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2bfba49183]
[strallc:571330] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2bfba4b093]
[strallc:571330] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2bfba4bc57]
[strallc:571330] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(main+0x4f)[0x5614bdc77e9f]
[strallc:571330] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2bfae29d90]
[strallc:571330] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2bfae29e40]
[strallc:571330] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElementUnitTests(_start+0x25)[0x5614bdc77f95]
[strallc:571330] *** End of error message ***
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
"runElementUnitTests" end time: Nov 19 03:53 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.38e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000684 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000194 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.51e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.67e-05 sec)

Total Time: 0.00112 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 19 03:53 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTensorNormUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000368 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000134 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000105 sec)

Total Time: 0.000755 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 19 03:53 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.38e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.03e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.15e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.33e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.39e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.8e-06 sec)

Total Time: 0.000122 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 19 03:53 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermostaticUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.54e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000169 sec)
[strallc:571358] *** Process received signal ***
[strallc:571358] Signal: Floating point exception (8)
[strallc:571358] Signal code: Invalid floating point operation (7)
[strallc:571358] Failing at address: 0x7fc4cf348120
[strallc:571358] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc4d4642520]
[strallc:571358] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc4cf348120]
[strallc:571358] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc4cf2c8c1a]
[strallc:571358] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc4cf3683e3]
[strallc:571358] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc4cf064a13]
[strallc:571358] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc4cf120ce5]
[strallc:571358] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc4cf6f02c3]
[strallc:571358] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc4cf6f97f9]
[strallc:571358] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc4cf69a628]
[strallc:571358] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc4cf69dc2d]
[strallc:571358] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc4cf69dea9]
[strallc:571358] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc4d4cafd23]
[strallc:571358] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc4d575848f]
[strallc:571358] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc4d5767d75]
[strallc:571358] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc4ddfffda5]
[strallc:571358] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc4de000285]
[strallc:571358] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c0613d5c78]
[strallc:571358] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc4d57e01cb]
[strallc:571358] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc4d57e6183]
[strallc:571358] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc4d57e8093]
[strallc:571358] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc4d57e8c57]
[strallc:571358] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55c0613c51ef]
[strallc:571358] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc4d4629d90]
[strallc:571358] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc4d4629e40]
[strallc:571358] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55c0613c52e5]
[strallc:571358] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 19 03:53 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.44e-06)

Running unit tests ...

[strallc:571365] *** Process received signal ***
[strallc:571365] Signal: Floating point exception (8)
[strallc:571365] Signal code: Invalid floating point operation (7)
[strallc:571365] Failing at address: 0x7fa9ea948120
[strallc:571365] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa9efc42520]
[strallc:571365] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa9ea948120]
[strallc:571365] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa9ea8c8c1a]
[strallc:571365] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa9ea9683e3]
[strallc:571365] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa9ea664a13]
[strallc:571365] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa9ea720ce5]
[strallc:571365] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa9eacf02c3]
[strallc:571365] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa9eacf97f9]
[strallc:571365] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa9eac9a628]
[strallc:571365] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa9eac9dc2d]
[strallc:571365] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa9eac9dea9]
[strallc:571365] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa9f0396d23]
[strallc:571365] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa9f0d8948f]
[strallc:571365] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa9f0d98d75]
[strallc:571365] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa9f96c5da5]
[strallc:571365] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa9f96c6285]
[strallc:571365] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d0087c6323]
[strallc:571365] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa9f0eb91cb]
[strallc:571365] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa9f0ebf183]
[strallc:571365] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa9f0ec1093]
[strallc:571365] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa9f0ec1c57]
[strallc:571365] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55d0087b611f]
[strallc:571365] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa9efc29d90]
[strallc:571365] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa9efc29e40]
[strallc:571365] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55d0087b6215]
[strallc:571365] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 19 03:53 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

[strallc:571372] *** Process received signal ***
[strallc:571372] Signal: Floating point exception (8)
[strallc:571372] Signal code: Invalid floating point operation (7)
[strallc:571372] Failing at address: 0x7f7e5e148120
[strallc:571372] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7e63442520]
[strallc:571372] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7e5e148120]
[strallc:571372] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7e5e0c8c1a]
[strallc:571372] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7e5e1683e3]
[strallc:571372] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7e5de64a13]
[strallc:571372] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7e5df20ce5]
[strallc:571372] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7e5e4f02c3]
[strallc:571372] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7e5e4f97f9]
[strallc:571372] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7e5e49a628]
[strallc:571372] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7e5e49dc2d]
[strallc:571372] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7e5e49dea9]
[strallc:571372] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7e64514d23]
[strallc:571372] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7e6459b48f]
[strallc:571372] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7e645aad75]
[strallc:571372] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7e6cfbbda5]
[strallc:571372] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7e6cfbc285]
[strallc:571372] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x559c24552273]
[strallc:571372] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7e6cf881cb]
[strallc:571372] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7e6cf8e183]
[strallc:571372] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7e6cf90093]
[strallc:571372] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7e6cf90c57]
[strallc:571372] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x559c2453d95f]
[strallc:571372] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7e63429d90]
[strallc:571372] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7e63429e40]
[strallc:571372] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x559c2453da55]
[strallc:571372] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 19 03:53 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelasticUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

[strallc:571379] *** Process received signal ***
[strallc:571379] Signal: Floating point exception (8)
[strallc:571379] Signal code: Invalid floating point operation (7)
[strallc:571379] Failing at address: 0x7ffa27148120
[strallc:571379] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffa2c442520]
[strallc:571379] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffa27148120]
[strallc:571379] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffa270c8c1a]
[strallc:571379] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffa271683e3]
[strallc:571379] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffa26e64a13]
[strallc:571379] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffa26f20ce5]
[strallc:571379] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffa274f02c3]
[strallc:571379] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffa274f97f9]
[strallc:571379] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffa2749a628]
[strallc:571379] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffa2749dc2d]
[strallc:571379] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffa2749dea9]
[strallc:571379] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffa2cb89d23]
[strallc:571379] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffa2d50148f]
[strallc:571379] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffa2d510d75]
[strallc:571379] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7ffa35e41540]
[strallc:571379] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x556a1ab0bc89]
[strallc:571379] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffa35ce91cb]
[strallc:571379] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffa35cef183]
[strallc:571379] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffa35cf1093]
[strallc:571379] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffa35cf1c57]
[strallc:571379] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x556a1ab0890f]
[strallc:571379] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffa2c429d90]
[strallc:571379] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffa2c429e40]
[strallc:571379] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x556a1ab08a05]
[strallc:571379] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 19 03:53 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.62e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.25e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.09e-05 sec)
[strallc:571386] *** Process received signal ***
[strallc:571386] Signal: Floating point exception (8)
[strallc:571386] Signal code: Invalid floating point operation (7)
[strallc:571386] Failing at address: 0x7f410a948120
[strallc:571386] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4110e42520]
[strallc:571386] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f410a948120]
[strallc:571386] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f410a8c8c1a]
[strallc:571386] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f410a9683e3]
[strallc:571386] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f410a664a13]
[strallc:571386] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f410a720ce5]
[strallc:571386] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f410acf02c3]
[strallc:571386] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f410acf97f9]
[strallc:571386] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f410ac9a628]
[strallc:571386] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f410ac9dc2d]
[strallc:571386] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f410ac9dea9]
[strallc:571386] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4111966d23]
[strallc:571386] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f41119e848f]
[strallc:571386] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f41119f7d75]
[strallc:571386] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f411af1ada5]
[strallc:571386] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f411af1b285]
[strallc:571386] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56296da67138]
[strallc:571386] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f411aee71cb]
[strallc:571386] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f411aeed183]
[strallc:571386] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f411aeef093]
[strallc:571386] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f411aeefc57]
[strallc:571386] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(main+0x4f)[0x56296da5d79f]
[strallc:571386] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4110e29d90]
[strallc:571386] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4110e29e40]
[strallc:571386] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressUnitTests(_start+0x25)[0x56296da5d895]
[strallc:571386] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 19 03:53 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectrostaticsUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

[strallc:571393] *** Process received signal ***
[strallc:571393] Signal: Floating point exception (8)
[strallc:571393] Signal code: Invalid floating point operation (7)
[strallc:571393] Failing at address: 0x7f91bad48120
[strallc:571393] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f91c0042520]
[strallc:571393] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f91bad48120]
[strallc:571393] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f91bacc8c1a]
[strallc:571393] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f91bad683e3]
[strallc:571393] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f91baa64a13]
[strallc:571393] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f91bab20ce5]
[strallc:571393] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f91bb0f02c3]
[strallc:571393] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f91bb0f97f9]
[strallc:571393] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f91bb09a628]
[strallc:571393] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f91bb09dc2d]
[strallc:571393] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f91bb09dea9]
[strallc:571393] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f91c0796d23]
[strallc:571393] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f91c114048f]
[strallc:571393] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f91c114fd75]
[strallc:571393] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f91c9a78da5]
[strallc:571393] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f91c9a79285]
[strallc:571393] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a67b13b748]
[strallc:571393] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f91c991e1cb]
[strallc:571393] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f91c9924183]
[strallc:571393] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f91c9926093]
[strallc:571393] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f91c9926c57]
[strallc:571393] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55a67b13690f]
[strallc:571393] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f91c0029d90]
[strallc:571393] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f91c0029e40]
[strallc:571393] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55a67b136a05]
[strallc:571393] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 19 03:53 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElectroelasticUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.56e-06)

Running unit tests ...

[strallc:571400] *** Process received signal ***
[strallc:571400] Signal: Floating point exception (8)
[strallc:571400] Signal code: Invalid floating point operation (7)
[strallc:571400] Failing at address: 0x7fedcdb48120
[strallc:571400] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fedd2e42520]
[strallc:571400] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fedcdb48120]
[strallc:571400] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fedcdac8c1a]
[strallc:571400] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fedcdb683e3]
[strallc:571400] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fedcd864a13]
[strallc:571400] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fedcd920ce5]
[strallc:571400] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fedcdef02c3]
[strallc:571400] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fedcdef97f9]
[strallc:571400] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fedcde9a628]
[strallc:571400] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fedcde9dc2d]
[strallc:571400] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fedcde9dea9]
[strallc:571400] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fedd3596d23]
[strallc:571400] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fedd3f8548f]
[strallc:571400] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fedd3f94d75]
[strallc:571400] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7feddc8beda5]
[strallc:571400] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feddc8bf285]
[strallc:571400] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x561d690b5ed3]
[strallc:571400] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fedd40b91cb]
[strallc:571400] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fedd40bf183]
[strallc:571400] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fedd40c1093]
[strallc:571400] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fedd40c1c57]
[strallc:571400] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x561d690b3f5f]
[strallc:571400] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fedd2e29d90]
[strallc:571400] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fedd2e29e40]
[strallc:571400] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x561d690b4055]
[strallc:571400] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 19 03:53 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.38e-06)

Running unit tests ...

[strallc:571407] *** Process received signal ***
[strallc:571407] Signal: Floating point exception (8)
[strallc:571407] Signal code: Invalid floating point operation (7)
[strallc:571407] Failing at address: 0x7ff99ab48120
[strallc:571407] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff99fe42520]
[strallc:571407] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff99ab48120]
[strallc:571407] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff99aac8c1a]
[strallc:571407] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff99ab683e3]
[strallc:571407] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff99a864a13]
[strallc:571407] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff99a920ce5]
[strallc:571407] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff99aef02c3]
[strallc:571407] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff99aef97f9]
[strallc:571407] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff99ae9a628]
[strallc:571407] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff99ae9dc2d]
[strallc:571407] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff99ae9dea9]
[strallc:571407] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff9a0596d23]
[strallc:571407] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff9a0f4048f]
[strallc:571407] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff9a0f4fd75]
[strallc:571407] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7ff9a9892540]
[strallc:571407] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55a60b418562]
[strallc:571407] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff9a973a1cb]
[strallc:571407] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff9a9740183]
[strallc:571407] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff9a9742093]
[strallc:571407] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff9a9742c57]
[strallc:571407] [20] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55a60b41684f]
[strallc:571407] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff99fe29d90]
[strallc:571407] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff99fe29e40]
[strallc:571407] [23] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55a60b416945]
[strallc:571407] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 19 03:53 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.65e-06)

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
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000053 s

TachoSolver: Release
====================
[Passed] (0.000791 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000196 sec)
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
[Passed] (0.000172 sec)
[strallc:571414] *** Process received signal ***
[strallc:571414] Signal: Floating point exception (8)
[strallc:571414] Signal code: Invalid floating point operation (7)
[strallc:571414] Failing at address: 0x7f2bd4348120
[strallc:571414] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2bda442520]
[strallc:571414] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2bd4348120]
[strallc:571414] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2bd42c8c1a]
[strallc:571414] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2bd43683e3]
[strallc:571414] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2bd4064a13]
[strallc:571414] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2bd4120ce5]
[strallc:571414] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2bd46f02c3]
[strallc:571414] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2bd46f97f9]
[strallc:571414] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2bd469a628]
[strallc:571414] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2bd469dc2d]
[strallc:571414] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2bd469dea9]
[strallc:571414] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2bdb557d23]
[strallc:571414] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2bdc25048f]
[strallc:571414] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2bdc25fd75]
[strallc:571414] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2be4b85da5]
[strallc:571414] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2be4b86285]
[strallc:571414] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55d8271e1b56]
[strallc:571414] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2bdb6b91cb]
[strallc:571414] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2bdb6bf183]
[strallc:571414] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2bdb6c1093]
[strallc:571414] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2bdb6c1c57]
[strallc:571414] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55d8271d3fff]
[strallc:571414] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2bda429d90]
[strallc:571414] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2bda429e40]
[strallc:571414] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55d8271d40f5]
[strallc:571414] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 19 03:53 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000221 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.63e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000119 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.47e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.67e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.3e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.26e-05 sec)
[strallc:571421] *** Process received signal ***
[strallc:571421] Signal: Floating point exception (8)
[strallc:571421] Signal code: Invalid floating point operation (7)
[strallc:571421] Failing at address: 0x7f68c1748120
[strallc:571421] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f68c7c42520]
[strallc:571421] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f68c1748120]
[strallc:571421] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f68c16c8c1a]
[strallc:571421] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f68c17683e3]
[strallc:571421] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f68c1464a13]
[strallc:571421] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f68c1520ce5]
[strallc:571421] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f68c1af02c3]
[strallc:571421] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f68c1af97f9]
[strallc:571421] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f68c1a9a628]
[strallc:571421] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f68c1a9dc2d]
[strallc:571421] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f68c1a9dea9]
[strallc:571421] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f68c943bd23]
[strallc:571421] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f68c94b048f]
[strallc:571421] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f68c94bfd75]
[strallc:571421] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f68d1dfeda5]
[strallc:571421] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f68d1dff285]
[strallc:571421] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563a08d49ca8]
[strallc:571421] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f68c95e01cb]
[strallc:571421] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f68c95e6183]
[strallc:571421] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f68c95e8093]
[strallc:571421] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f68c95e8c57]
[strallc:571421] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x563a08d40e1f]
[strallc:571421] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f68c7c29d90]
[strallc:571421] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f68c7c29e40]
[strallc:571421] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x563a08d40f15]
[strallc:571421] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 19 03:53 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.25e-06)

Running unit tests ...

[strallc:571428] *** Process received signal ***
[strallc:571428] Signal: Floating point exception (8)
[strallc:571428] Signal code: Invalid floating point operation (7)
[strallc:571428] Failing at address: 0x7efc56148120
[strallc:571428] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efc5c642520]
[strallc:571428] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efc56148120]
[strallc:571428] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efc560c8c1a]
[strallc:571428] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efc561683e3]
[strallc:571428] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efc55e64a13]
[strallc:571428] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efc55f20ce5]
[strallc:571428] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efc564f02c3]
[strallc:571428] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efc564f97f9]
[strallc:571428] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efc5649a628]
[strallc:571428] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efc5649dc2d]
[strallc:571428] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7efc5649dea9]
[strallc:571428] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7efc5d166d23]
[strallc:571428] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efc5d1e848f]
[strallc:571428] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efc5d1f7d75]
[strallc:571428] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efc667abda5]
[strallc:571428] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efc667ac285]
[strallc:571428] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b138e9980f]
[strallc:571428] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efc666e91cb]
[strallc:571428] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efc666ef183]
[strallc:571428] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efc666f1093]
[strallc:571428] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efc666f1c57]
[strallc:571428] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b138e95d5f]
[strallc:571428] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efc5c629d90]
[strallc:571428] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efc5c629e40]
[strallc:571428] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b138e95e55]
[strallc:571428] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 19 03:53 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.33e-06)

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
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000104 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000056 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00838 sec)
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
             time for copying A into supernodes:                0.000006 s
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
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00505 sec)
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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000080 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.062995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.245455e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.646964e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.853252e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.277945e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.698407e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.300279e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.685044e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.425662e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.253995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.125029e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.234458e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.621976e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.336024e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.015791e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.349882e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.726296e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.444690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.515540e-13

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
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
[Passed] (0.0358 sec)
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

TachoSolver: Release
====================
[Passed] (0.00432 sec)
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
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000013 s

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
[Passed] (0.00407 sec)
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
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.404955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000044 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.555530e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.356918e-12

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
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.430868e-12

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
             time for numeric solve:                            0.000005 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.642089e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.649669e-12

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
[Passed] (0.0184 sec)

Total Time: 0.0761 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 19 03:53 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.96e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.4e-05 sec)
[strallc:571442] *** Process received signal ***
[strallc:571442] Signal: Floating point exception (8)
[strallc:571442] Signal code: Invalid floating point operation (7)
[strallc:571442] Failing at address: 0x7f0a2c548120
[strallc:571442] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0a31842520]
[strallc:571442] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0a2c548120]
[strallc:571442] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0a2c4c8c1a]
[strallc:571442] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0a2c5683e3]
[strallc:571442] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0a2c264a13]
[strallc:571442] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0a2c320ce5]
[strallc:571442] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0a2c8f02c3]
[strallc:571442] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0a2c8f97f9]
[strallc:571442] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0a2c89a628]
[strallc:571442] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0a2c89dc2d]
[strallc:571442] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0a2c89dea9]
[strallc:571442] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0a32907d23]
[strallc:571442] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0a3298948f]
[strallc:571442] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0a32998d75]
[strallc:571442] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0a3b2c7da5]
[strallc:571442] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0a3b2c8285]
[strallc:571442] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x56095a46a74b]
[strallc:571442] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0a32ab91cb]
[strallc:571442] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0a32abf183]
[strallc:571442] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0a32ac1093]
[strallc:571442] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0a32ac1c57]
[strallc:571442] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x56095a45a29f]
[strallc:571442] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0a31829d90]
[strallc:571442] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0a31829e40]
[strallc:571442] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x56095a45a395]
[strallc:571442] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 19 03:53 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.08e-06)

Running unit tests ...

[strallc:571449] *** Process received signal ***
[strallc:571449] Signal: Floating point exception (8)
[strallc:571449] Signal code: Invalid floating point operation (7)
[strallc:571449] Failing at address: 0x7fac60f48120
[strallc:571449] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fac66242520]
[strallc:571449] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fac60f48120]
[strallc:571449] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fac60ec8c1a]
[strallc:571449] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fac60f683e3]
[strallc:571449] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fac60c64a13]
[strallc:571449] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fac60d20ce5]
[strallc:571449] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fac612f02c3]
[strallc:571449] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fac612f97f9]
[strallc:571449] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fac6129a628]
[strallc:571449] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fac6129dc2d]
[strallc:571449] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7fac6129dea9]
[strallc:571449] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7fac67327d23]
[strallc:571449] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fac673a948f]
[strallc:571449] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fac673b8d75]
[strallc:571449] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fac6fceeda5]
[strallc:571449] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fac6fcef285]
[strallc:571449] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55625deed888]
[strallc:571449] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fac674b91cb]
[strallc:571449] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fac674bf183]
[strallc:571449] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fac674c1093]
[strallc:571449] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fac674c1c57]
[strallc:571449] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55625decfaef]
[strallc:571449] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fac66229d90]
[strallc:571449] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fac66229e40]
[strallc:571449] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55625decfbe5]
[strallc:571449] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 19 03:53 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

[strallc:571456] *** Process received signal ***
[strallc:571456] Signal: Floating point exception (8)
[strallc:571456] Signal code: Invalid floating point operation (7)
[strallc:571456] Failing at address: 0x7f9517f48120
[strallc:571456] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f951e442520]
[strallc:571456] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9517f48120]
[strallc:571456] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9517ec8c1a]
[strallc:571456] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9517f683e3]
[strallc:571456] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9517c64a13]
[strallc:571456] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-4jahnzqgbvdaa7stsrjfzsyvcboz2kd5/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9517d20ce5]
[strallc:571456] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95182f02c3]
[strallc:571456] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95182f97f9]
[strallc:571456] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f951829a628]
[strallc:571456] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f951829dc2d]
[strallc:571456] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-onfcy5wsypeqbsfifjhdlttqiq3nwph3/lib/libnetcdf.so.19(nc__create+0x19)[0x7f951829dea9]
[strallc:571456] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libexodus.so.14(ex_create_int+0x83)[0x7f951eb96d23]
[strallc:571456] [12] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f951f54048f]
[strallc:571456] [13] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f951f54fd75]
[strallc:571456] [14] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f952849fda5]
[strallc:571456] [15] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f95284a0285]
[strallc:571456] [16] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x560971e31033]
[strallc:571456] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f951fcb91cb]
[strallc:571456] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f951fcbf183]
[strallc:571456] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f951fcc1093]
[strallc:571456] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-x6pcnxvjljrxgq57e7k6i5xsbqt7x232/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f951fcc1c57]
[strallc:571456] [21] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x560971e28bef]
[strallc:571456] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f951e429d90]
[strallc:571456] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f951e429e40]
[strallc:571456] [24] /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x560971e28ce5]
[strallc:571456] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 19 03:53 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runTachoSolverUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.28e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.3873e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 5.611e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000231 s
             total time spent:                                  0.000250 s

ExternalInterface:: factorize time 0.0002743
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000055 s
             total time spent:                                  0.000063 s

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

tacho:: solve time (10) = 0.000280953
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

tacho:: solve time (10) = 0.000192867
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

ExternalInterface:: analyze time 1.3137e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.299e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000110 s
             total time spent:                                  0.000111 s

ExternalInterface:: factorize time 0.000130054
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

tacho:: solve time (10) = 0.000209598
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000011 s

results after refactoring (numeric only) matrix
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

tacho:: solve time (10) = 0.000214133
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00159 sec)

Total Time: 0.00169 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 19 03:53 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-ak7ac3kkkqwfnijd4u56hyky2k35x5ms/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests
"runMeshMapUnitTests" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.22e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.015 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00709 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00529 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.58e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.91e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00357 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00353 sec)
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
 [FAILED]  (0.00123 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00369 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00357 sec)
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
 [FAILED]  (0.00132 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00358 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.1 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.4 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[49484,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.65 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 19 03:53 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-4drjzsy/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 19 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.9e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.3e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (7e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.00013 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.9e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)

Total Time: 0.000685 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 19 03:53 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 19 03:53 MST
