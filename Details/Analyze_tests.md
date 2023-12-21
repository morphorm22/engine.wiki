Start testing: Dec 21 04:16 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.95e-06)

Running unit tests ...

[strallc:1159771] *** Process received signal ***
[strallc:1159771] Signal: Floating point exception (8)
[strallc:1159771] Signal code: Invalid floating point operation (7)
[strallc:1159771] Failing at address: 0x7f8744b48120
[strallc:1159771] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8749e42520]
[strallc:1159771] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8744b48120]
[strallc:1159771] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8744ac8c1a]
[strallc:1159771] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8744b683e3]
[strallc:1159771] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8744864a13]
[strallc:1159771] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8744920ce5]
[strallc:1159771] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8744ef02c3]
[strallc:1159771] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8744ef97f9]
[strallc:1159771] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8744e9a628]
[strallc:1159771] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8744e9dc2d]
[strallc:1159771] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8744e9dea9]
[strallc:1159771] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f874a996d23]
[strallc:1159771] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f874af3248f]
[strallc:1159771] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f874af41d75]
[strallc:1159771] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8753a6eda5]
[strallc:1159771] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8753a6f285]
[strallc:1159771] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x557f49267796]
[strallc:1159771] [17] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x557f492691ad]
[strallc:1159771] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8753a3b1cb]
[strallc:1159771] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8753a41183]
[strallc:1159771] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8753a43093]
[strallc:1159771] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8753a43c57]
[strallc:1159771] [22] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x557f4923fb7f]
[strallc:1159771] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8749e29d90]
[strallc:1159771] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8749e29e40]
[strallc:1159771] [25] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x557f4923fc75]
[strallc:1159771] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 21 04:16 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runBLASUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.29e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (4.95e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.05e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.29e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (3.95e-06 sec)
[strallc:1159778] *** Process received signal ***
[strallc:1159778] Signal: Floating point exception (8)
[strallc:1159778] Signal code: Invalid floating point operation (7)
[strallc:1159778] Failing at address: 0x7f1d1c348120
[strallc:1159778] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1d2b242520]
[strallc:1159778] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1d1c348120]
[strallc:1159778] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1d1c2c8c1a]
[strallc:1159778] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1d1c3683e3]
[strallc:1159778] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1d1c064a13]
[strallc:1159778] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1d1c120ce5]
[strallc:1159778] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1d1c6f02c3]
[strallc:1159778] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1d1c6f97f9]
[strallc:1159778] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1d1c69a628]
[strallc:1159778] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1d1c69dc2d]
[strallc:1159778] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1d1c69dea9]
[strallc:1159778] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1d2b470d23]
[strallc:1159778] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1d2b90148f]
[strallc:1159778] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1d2b910d75]
[strallc:1159778] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1d2c4adda5]
[strallc:1159778] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1d2c4ae285]
[strallc:1159778] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56196839eca8]
[strallc:1159778] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1d2c47a1cb]
[strallc:1159778] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1d2c480183]
[strallc:1159778] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1d2c482093]
[strallc:1159778] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1d2c482c57]
[strallc:1159778] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BLASUnitTests(main+0x4f)[0x56196839c9af]
[strallc:1159778] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1d2b229d90]
[strallc:1159778] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1d2b229e40]
[strallc:1159778] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BLASUnitTests(_start+0x25)[0x56196839caa5]
[strallc:1159778] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 21 04:16 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElectroThermalUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.86e-06)

Running unit tests ...

[strallc:1159785] *** Process received signal ***
[strallc:1159785] Signal: Floating point exception (8)
[strallc:1159785] Signal code: Invalid floating point operation (7)
[strallc:1159785] Failing at address: 0x7f4cf8b48120
[strallc:1159785] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4cfde42520]
[strallc:1159785] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4cf8b48120]
[strallc:1159785] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4cf8ac8c1a]
[strallc:1159785] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4cf8b683e3]
[strallc:1159785] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4cf8864a13]
[strallc:1159785] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4cf8920ce5]
[strallc:1159785] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4cf8ef02c3]
[strallc:1159785] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4cf8ef97f9]
[strallc:1159785] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4cf8e9a628]
[strallc:1159785] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4cf8e9dc2d]
[strallc:1159785] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4cf8e9dea9]
[strallc:1159785] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4cfe996d23]
[strallc:1159785] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4cfef3248f]
[strallc:1159785] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4cfef41d75]
[strallc:1159785] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4d07a53da5]
[strallc:1159785] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4d07a54285]
[strallc:1159785] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5634d7a92712]
[strallc:1159785] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4d07a201cb]
[strallc:1159785] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4d07a26183]
[strallc:1159785] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4d07a28093]
[strallc:1159785] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4d07a28c57]
[strallc:1159785] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5634d7a9044f]
[strallc:1159785] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4cfde29d90]
[strallc:1159785] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4cfde29e40]
[strallc:1159785] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5634d7a90545]
[strallc:1159785] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.22 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Dec 21 04:16 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.95e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00033 sec)
[strallc:1159792] *** Process received signal ***
[strallc:1159792] Signal: Floating point exception (8)
[strallc:1159792] Signal code: Invalid floating point operation (7)
[strallc:1159792] Failing at address: 0x7fbe12148120
[strallc:1159792] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbe17442520]
[strallc:1159792] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbe12148120]
[strallc:1159792] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe120c8c1a]
[strallc:1159792] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe121683e3]
[strallc:1159792] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe11e64a13]
[strallc:1159792] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe11f20ce5]
[strallc:1159792] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbe124f02c3]
[strallc:1159792] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbe124f97f9]
[strallc:1159792] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbe1249a628]
[strallc:1159792] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbe1249dc2d]
[strallc:1159792] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbe1249dea9]
[strallc:1159792] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbe18514d23]
[strallc:1159792] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbe1859b48f]
[strallc:1159792] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbe185aad75]
[strallc:1159792] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbe210bbda5]
[strallc:1159792] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbe210bc285]
[strallc:1159792] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x562dfd516d6e]
[strallc:1159792] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbe210881cb]
[strallc:1159792] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbe2108e183]
[strallc:1159792] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbe21090093]
[strallc:1159792] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbe21090c57]
[strallc:1159792] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x562dfd5128df]
[strallc:1159792] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbe17429d90]
[strallc:1159792] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbe17429e40]
[strallc:1159792] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x562dfd5129d5]
[strallc:1159792] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 21 04:16 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.55e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000183 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.18e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.01e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.23e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.99e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.04e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.99e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.91e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.54e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000194 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.44e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.52e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.83e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.8e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.28e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.25e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.2e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.01e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.01e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (5.99e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.03e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.96e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (5.99e-05 sec)

Total Time: 0.00239 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 21 04:16 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000234 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.95e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.00019 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00151 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00153 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000141 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000369 sec)

Total Time: 0.00433 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 21 04:16 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runMaterialBasisUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.54e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000467 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000155 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000144 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000152 sec)

Total Time: 0.00107 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 21 04:16 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runReadDataUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.85e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.33e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.22e-05 sec)
[strallc:1159820] *** Process received signal ***
[strallc:1159820] Signal: Floating point exception (8)
[strallc:1159820] Signal code: Invalid floating point operation (7)
[strallc:1159820] Failing at address: 0x7f10fcd48120
[strallc:1159820] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1102242520]
[strallc:1159820] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f10fcd48120]
[strallc:1159820] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f10fccc8c1a]
[strallc:1159820] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f10fcd683e3]
[strallc:1159820] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f10fca64a13]
[strallc:1159820] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f10fcb20ce5]
[strallc:1159820] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f10fd0f02c3]
[strallc:1159820] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f10fd0f97f9]
[strallc:1159820] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f10fd09a628]
[strallc:1159820] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f10fd09dc2d]
[strallc:1159820] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f10fd09dea9]
[strallc:1159820] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f11028afd23]
[strallc:1159820] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f110335848f]
[strallc:1159820] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1103367d75]
[strallc:1159820] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f110bbd7da5]
[strallc:1159820] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f110bbd8285]
[strallc:1159820] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x556a42895927]
[strallc:1159820] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f11033e01cb]
[strallc:1159820] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f11033e6183]
[strallc:1159820] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f11033e8093]
[strallc:1159820] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f11033e8c57]
[strallc:1159820] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ReadDataUnitTests(main+0x4f)[0x556a4289157f]
[strallc:1159820] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1102229d90]
[strallc:1159820] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1102229e40]
[strallc:1159820] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ReadDataUnitTests(_start+0x25)[0x556a42891675]
[strallc:1159820] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 21 04:16 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[strallc:1159827] *** Process received signal ***
[strallc:1159827] Signal: Floating point exception (8)
[strallc:1159827] Signal code: Invalid floating point operation (7)
[strallc:1159827] Failing at address: 0x7fb23df48120
[strallc:1159827] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb243242520]
[strallc:1159827] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb23df48120]
[strallc:1159827] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb23dec8c1a]
[strallc:1159827] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb23df683e3]
[strallc:1159827] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb23dc64a13]
[strallc:1159827] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb23dd20ce5]
[strallc:1159827] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb23e2f02c3]
[strallc:1159827] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb23e2f97f9]
[strallc:1159827] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb23e29a628]
[strallc:1159827] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb23e29dc2d]
[strallc:1159827] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb23e29dea9]
[strallc:1159827] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb243996d23]
[strallc:1159827] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb24433c48f]
[strallc:1159827] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb24434bd75]
[strallc:1159827] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb24cd75da5]
[strallc:1159827] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb24cd76285]
[strallc:1159827] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55ade99d0b82]
[strallc:1159827] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb24cc1b1cb]
[strallc:1159827] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb24cc21183]
[strallc:1159827] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb24cc23093]
[strallc:1159827] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb24cc23c57]
[strallc:1159827] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55ade99ce3df]
[strallc:1159827] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb243229d90]
[strallc:1159827] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb243229e40]
[strallc:1159827] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55ade99ce4d5]
[strallc:1159827] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 21 04:16 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElementUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.31e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (6.73e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.24e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.57e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.08e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.44e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.71e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.81e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.05e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.39e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.49e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.61e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.19e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.87e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000179 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000182 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.5e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.07e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.94e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.7e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.96e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000133 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.52e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.25e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.65e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.34e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.65e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.22e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.29e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (1.99e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.16e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.84e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.23e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.39e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.01e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.29e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.47e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.1e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.01e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.46e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.9e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.99e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.5e-05 sec)
[strallc:1159834] *** Process received signal ***
[strallc:1159834] Signal: Floating point exception (8)
[strallc:1159834] Signal code: Invalid floating point operation (7)
[strallc:1159834] Failing at address: 0x7fc79c948120
[strallc:1159834] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc7aac42520]
[strallc:1159834] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc79c948120]
[strallc:1159834] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc79c8c8c1a]
[strallc:1159834] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc79c9683e3]
[strallc:1159834] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc79c664a13]
[strallc:1159834] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc79c720ce5]
[strallc:1159834] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc79ccb52c3]
[strallc:1159834] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc79ccbe7f9]
[strallc:1159834] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc79cc5f628]
[strallc:1159834] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc79cc62c2d]
[strallc:1159834] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc79cc62ea9]
[strallc:1159834] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc7ab270d23]
[strallc:1159834] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc7ab7ce48f]
[strallc:1159834] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc7ab7ddd75]
[strallc:1159834] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc7abb64da5]
[strallc:1159834] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc7abb65285]
[strallc:1159834] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564daf5589a8]
[strallc:1159834] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc7aba0a1cb]
[strallc:1159834] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc7aba10183]
[strallc:1159834] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc7aba12093]
[strallc:1159834] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc7aba12c57]
[strallc:1159834] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElementUnitTests(main+0x4f)[0x564daf52ee9f]
[strallc:1159834] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc7aac29d90]
[strallc:1159834] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc7aac29e40]
[strallc:1159834] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElementUnitTests(_start+0x25)[0x564daf52ef95]
[strallc:1159834] *** End of error message ***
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
"runElementUnitTests" end time: Dec 21 04:16 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.98e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000223 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.11e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.99e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5.14e-06 sec)

Total Time: 0.000373 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 21 04:16 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runTensorNormUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.71e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000369 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000134 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000107 sec)

Total Time: 0.000773 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 21 04:16 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.57e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.49e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.6e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.49e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.03e-05 sec)

Total Time: 0.000122 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 21 04:16 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runThermostaticUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.98e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000382 sec)
[strallc:1159862] *** Process received signal ***
[strallc:1159862] Signal: Floating point exception (8)
[strallc:1159862] Signal code: Invalid floating point operation (7)
[strallc:1159862] Failing at address: 0x7f95d9548120
[strallc:1159862] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f95de842520]
[strallc:1159862] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f95d9548120]
[strallc:1159862] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f95d94c8c1a]
[strallc:1159862] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f95d95683e3]
[strallc:1159862] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f95d9264a13]
[strallc:1159862] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f95d9320ce5]
[strallc:1159862] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95d98f02c3]
[strallc:1159862] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95d98f97f9]
[strallc:1159862] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f95d989a628]
[strallc:1159862] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f95d989dc2d]
[strallc:1159862] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f95d989dea9]
[strallc:1159862] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f95df373d23]
[strallc:1159862] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f95df3e848f]
[strallc:1159862] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f95df3f7d75]
[strallc:1159862] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f95e8410da5]
[strallc:1159862] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f95e8411285]
[strallc:1159862] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56393be46c68]
[strallc:1159862] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95e83dd1cb]
[strallc:1159862] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f95e83e3183]
[strallc:1159862] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f95e83e5093]
[strallc:1159862] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f95e83e5c57]
[strallc:1159862] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermostaticUnitTests(main+0x4f)[0x56393be3622f]
[strallc:1159862] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f95de829d90]
[strallc:1159862] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f95de829e40]
[strallc:1159862] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermostaticUnitTests(_start+0x25)[0x56393be36325]
[strallc:1159862] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.22 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Dec 21 04:16 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElastostaticUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

[strallc:1159869] *** Process received signal ***
[strallc:1159869] Signal: Floating point exception (8)
[strallc:1159869] Signal code: Invalid floating point operation (7)
[strallc:1159869] Failing at address: 0x7fea46d48120
[strallc:1159869] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fea4c042520]
[strallc:1159869] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fea46d48120]
[strallc:1159869] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fea46cc8c1a]
[strallc:1159869] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fea46d683e3]
[strallc:1159869] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fea46a64a13]
[strallc:1159869] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fea46b20ce5]
[strallc:1159869] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fea470f02c3]
[strallc:1159869] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fea470f97f9]
[strallc:1159869] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fea4709a628]
[strallc:1159869] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fea4709dc2d]
[strallc:1159869] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fea4709dea9]
[strallc:1159869] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fea4cb73d23]
[strallc:1159869] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fea4cbe848f]
[strallc:1159869] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fea4cbf7d75]
[strallc:1159869] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fea55c1eda5]
[strallc:1159869] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fea55c1f285]
[strallc:1159869] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x563964091323]
[strallc:1159869] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fea55beb1cb]
[strallc:1159869] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fea55bf1183]
[strallc:1159869] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fea55bf3093]
[strallc:1159869] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fea55bf3c57]
[strallc:1159869] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56396408111f]
[strallc:1159869] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fea4c029d90]
[strallc:1159869] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fea4c029e40]
[strallc:1159869] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticUnitTests(_start+0x25)[0x563964081215]
[strallc:1159869] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 21 04:16 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

[strallc:1159876] *** Process received signal ***
[strallc:1159876] Signal: Floating point exception (8)
[strallc:1159876] Signal code: Invalid floating point operation (7)
[strallc:1159876] Failing at address: 0x7fed82148120
[strallc:1159876] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fed87442520]
[strallc:1159876] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fed82148120]
[strallc:1159876] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fed820c8c1a]
[strallc:1159876] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fed821683e3]
[strallc:1159876] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fed81e64a13]
[strallc:1159876] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fed81f20ce5]
[strallc:1159876] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fed824f02c3]
[strallc:1159876] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fed824f97f9]
[strallc:1159876] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fed8249a628]
[strallc:1159876] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fed8249dc2d]
[strallc:1159876] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fed8249dea9]
[strallc:1159876] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fed87b96d23]
[strallc:1159876] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fed8858948f]
[strallc:1159876] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fed88598d75]
[strallc:1159876] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fed90fc6da5]
[strallc:1159876] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fed90fc7285]
[strallc:1159876] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55c25a323273]
[strallc:1159876] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fed886b91cb]
[strallc:1159876] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fed886bf183]
[strallc:1159876] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fed886c1093]
[strallc:1159876] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fed886c1c57]
[strallc:1159876] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55c25a30e95f]
[strallc:1159876] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fed87429d90]
[strallc:1159876] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fed87429e40]
[strallc:1159876] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55c25a30ea55]
[strallc:1159876] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 21 04:16 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runThermoelasticUnitTests" start time: Dec 21 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

[strallc:1159884] *** Process received signal ***
[strallc:1159884] Signal: Floating point exception (8)
[strallc:1159884] Signal code: Invalid floating point operation (7)
[strallc:1159884] Failing at address: 0x7f0f04b48120
[strallc:1159884] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0f09e42520]
[strallc:1159884] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0f04b48120]
[strallc:1159884] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0f04ac8c1a]
[strallc:1159884] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0f04b683e3]
[strallc:1159884] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0f04864a13]
[strallc:1159884] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0f04920ce5]
[strallc:1159884] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0f04ef02c3]
[strallc:1159884] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0f04ef97f9]
[strallc:1159884] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0f04e9a628]
[strallc:1159884] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0f04e9dc2d]
[strallc:1159884] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0f04e9dea9]
[strallc:1159884] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0f0af34d23]
[strallc:1159884] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0f0afa948f]
[strallc:1159884] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0f0afb8d75]
[strallc:1159884] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f0f139f6540]
[strallc:1159884] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55787761ec89]
[strallc:1159884] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0f0b0b91cb]
[strallc:1159884] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0f0b0bf183]
[strallc:1159884] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0f0b0c1093]
[strallc:1159884] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0f0b0c1c57]
[strallc:1159884] [20] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55787761b90f]
[strallc:1159884] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0f09e29d90]
[strallc:1159884] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0f09e29e40]
[strallc:1159884] [23] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55787761ba05]
[strallc:1159884] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 21 04:17 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runAugLagStressUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.48e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.68e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.22e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.02e-05 sec)
[strallc:1159891] *** Process received signal ***
[strallc:1159891] Signal: Floating point exception (8)
[strallc:1159891] Signal code: Invalid floating point operation (7)
[strallc:1159891] Failing at address: 0x7f5182948120
[strallc:1159891] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5188242520]
[strallc:1159891] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5182948120]
[strallc:1159891] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f51828c8c1a]
[strallc:1159891] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f51829683e3]
[strallc:1159891] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5182664a13]
[strallc:1159891] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5182720ce5]
[strallc:1159891] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5182cf02c3]
[strallc:1159891] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5182cf97f9]
[strallc:1159891] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5182c9a628]
[strallc:1159891] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5182c9dc2d]
[strallc:1159891] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5182c9dea9]
[strallc:1159891] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5188996d23]
[strallc:1159891] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5189a5148f]
[strallc:1159891] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5189a60d75]
[strallc:1159891] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f51923f9da5]
[strallc:1159891] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f51923fa285]
[strallc:1159891] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561ba1a0f138]
[strallc:1159891] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5189ab91cb]
[strallc:1159891] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5189abf183]
[strallc:1159891] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5189ac1093]
[strallc:1159891] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5189ac1c57]
[strallc:1159891] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressUnitTests(main+0x4f)[0x561ba1a0579f]
[strallc:1159891] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5188229d90]
[strallc:1159891] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5188229e40]
[strallc:1159891] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressUnitTests(_start+0x25)[0x561ba1a05895]
[strallc:1159891] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 21 04:17 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElectrostaticsUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

[strallc:1159901] *** Process received signal ***
[strallc:1159901] Signal: Floating point exception (8)
[strallc:1159901] Signal code: Invalid floating point operation (7)
[strallc:1159901] Failing at address: 0x7f18f5548120
[strallc:1159901] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f18fa842520]
[strallc:1159901] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f18f5548120]
[strallc:1159901] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f18f54c8c1a]
[strallc:1159901] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f18f55683e3]
[strallc:1159901] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f18f5264a13]
[strallc:1159901] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f18f5320ce5]
[strallc:1159901] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f18f58f02c3]
[strallc:1159901] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f18f58f97f9]
[strallc:1159901] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f18f589a628]
[strallc:1159901] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f18f589dc2d]
[strallc:1159901] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f18f589dea9]
[strallc:1159901] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f18fb373d23]
[strallc:1159901] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f18fb3e848f]
[strallc:1159901] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f18fb3f7d75]
[strallc:1159901] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1904423da5]
[strallc:1159901] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1904424285]
[strallc:1159901] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5630d2580748]
[strallc:1159901] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f19043f01cb]
[strallc:1159901] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f19043f6183]
[strallc:1159901] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f19043f8093]
[strallc:1159901] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f19043f8c57]
[strallc:1159901] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5630d257b90f]
[strallc:1159901] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f18fa829d90]
[strallc:1159901] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f18fa829e40]
[strallc:1159901] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5630d257ba05]
[strallc:1159901] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 21 04:17 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElectroelasticUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.1e-06)

Running unit tests ...

[strallc:1159908] *** Process received signal ***
[strallc:1159908] Signal: Floating point exception (8)
[strallc:1159908] Signal code: Invalid floating point operation (7)
[strallc:1159908] Failing at address: 0x7fcd4c548120
[strallc:1159908] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcd51842520]
[strallc:1159908] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcd4c548120]
[strallc:1159908] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcd4c4c8c1a]
[strallc:1159908] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcd4c5683e3]
[strallc:1159908] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcd4c264a13]
[strallc:1159908] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcd4c320ce5]
[strallc:1159908] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcd4c8f02c3]
[strallc:1159908] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcd4c8f97f9]
[strallc:1159908] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcd4c89a628]
[strallc:1159908] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcd4c89dc2d]
[strallc:1159908] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcd4c89dea9]
[strallc:1159908] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcd51eafd23]
[strallc:1159908] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcd5297848f]
[strallc:1159908] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcd52987d75]
[strallc:1159908] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcd5b314da5]
[strallc:1159908] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcd5b315285]
[strallc:1159908] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x56255770eed3]
[strallc:1159908] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcd529e01cb]
[strallc:1159908] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcd529e6183]
[strallc:1159908] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcd529e8093]
[strallc:1159908] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcd529e8c57]
[strallc:1159908] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x56255770cf5f]
[strallc:1159908] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcd51829d90]
[strallc:1159908] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcd51829e40]
[strallc:1159908] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x56255770d055]
[strallc:1159908] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 21 04:17 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.19e-06)

Running unit tests ...

[strallc:1159915] *** Process received signal ***
[strallc:1159915] Signal: Floating point exception (8)
[strallc:1159915] Signal code: Invalid floating point operation (7)
[strallc:1159915] Failing at address: 0x7ffb30b48120
[strallc:1159915] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffb35e42520]
[strallc:1159915] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffb30b48120]
[strallc:1159915] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb30ac8c1a]
[strallc:1159915] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb30b683e3]
[strallc:1159915] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb30864a13]
[strallc:1159915] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb30920ce5]
[strallc:1159915] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb30ef02c3]
[strallc:1159915] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb30ef97f9]
[strallc:1159915] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb30e9a628]
[strallc:1159915] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffb30e9dc2d]
[strallc:1159915] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb30e9dea9]
[strallc:1159915] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffb36f1ed23]
[strallc:1159915] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffb36fa548f]
[strallc:1159915] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffb36fb4d75]
[strallc:1159915] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7ffb3f9dd540]
[strallc:1159915] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x562fb3c75562]
[strallc:1159915] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffb370b91cb]
[strallc:1159915] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffb370bf183]
[strallc:1159915] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffb370c1093]
[strallc:1159915] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffb370c1c57]
[strallc:1159915] [20] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x562fb3c7384f]
[strallc:1159915] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffb35e29d90]
[strallc:1159915] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffb35e29e40]
[strallc:1159915] [23] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x562fb3c73945]
[strallc:1159915] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 21 04:17 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.7e-06)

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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000086 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000042 s

TachoSolver: Release
====================
[Passed] (0.000633 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000185 sec)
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
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000006 s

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
[Passed] (0.000173 sec)
[strallc:1159922] *** Process received signal ***
[strallc:1159922] Signal: Floating point exception (8)
[strallc:1159922] Signal code: Invalid floating point operation (7)
[strallc:1159922] Failing at address: 0x7f4039148120
[strallc:1159922] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f403e642520]
[strallc:1159922] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4039148120]
[strallc:1159922] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f40390c8c1a]
[strallc:1159922] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f40391683e3]
[strallc:1159922] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4038e64a13]
[strallc:1159922] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4038f20ce5]
[strallc:1159922] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f40394f02c3]
[strallc:1159922] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f40394f97f9]
[strallc:1159922] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f403949a628]
[strallc:1159922] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f403949dc2d]
[strallc:1159922] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f403949dea9]
[strallc:1159922] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f403f708d23]
[strallc:1159922] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f403f78a48f]
[strallc:1159922] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f403f799d75]
[strallc:1159922] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4048e1fda5]
[strallc:1159922] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4048e20285]
[strallc:1159922] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55920b684b56]
[strallc:1159922] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4048dec1cb]
[strallc:1159922] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4048df2183]
[strallc:1159922] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4048df4093]
[strallc:1159922] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4048df4c57]
[strallc:1159922] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55920b676fff]
[strallc:1159922] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f403e629d90]
[strallc:1159922] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f403e629e40]
[strallc:1159922] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55920b6770f5]
[strallc:1159922] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 21 04:17 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.93e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000212 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.25e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000117 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.24e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.45e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.13e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.04e-05 sec)
[strallc:1159929] *** Process received signal ***
[strallc:1159929] Signal: Floating point exception (8)
[strallc:1159929] Signal code: Invalid floating point operation (7)
[strallc:1159929] Failing at address: 0x7f0a67748120
[strallc:1159929] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0a6d042520]
[strallc:1159929] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0a67748120]
[strallc:1159929] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0a676c8c1a]
[strallc:1159929] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0a677683e3]
[strallc:1159929] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0a67464a13]
[strallc:1159929] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0a67520ce5]
[strallc:1159929] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0a67af02c3]
[strallc:1159929] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0a67af97f9]
[strallc:1159929] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0a67a9a628]
[strallc:1159929] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0a67a9dc2d]
[strallc:1159929] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0a67a9dea9]
[strallc:1159929] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0a6d796d23]
[strallc:1159929] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0a6e85148f]
[strallc:1159929] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0a6e860d75]
[strallc:1159929] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0a771fbda5]
[strallc:1159929] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0a771fc285]
[strallc:1159929] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b9c40ffca8]
[strallc:1159929] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0a6e8b91cb]
[strallc:1159929] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0a6e8bf183]
[strallc:1159929] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0a6e8c1093]
[strallc:1159929] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0a6e8c1c57]
[strallc:1159929] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55b9c40f6e1f]
[strallc:1159929] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0a6d029d90]
[strallc:1159929] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0a6d029e40]
[strallc:1159929] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55b9c40f6f15]
[strallc:1159929] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 21 04:17 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

[strallc:1159936] *** Process received signal ***
[strallc:1159936] Signal: Floating point exception (8)
[strallc:1159936] Signal code: Invalid floating point operation (7)
[strallc:1159936] Failing at address: 0x7f820b748120
[strallc:1159936] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8211042520]
[strallc:1159936] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f820b748120]
[strallc:1159936] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f820b6c8c1a]
[strallc:1159936] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f820b7683e3]
[strallc:1159936] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f820b464a13]
[strallc:1159936] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f820b520ce5]
[strallc:1159936] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f820baf02c3]
[strallc:1159936] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f820baf97f9]
[strallc:1159936] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f820ba9a628]
[strallc:1159936] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f820ba9dc2d]
[strallc:1159936] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f820ba9dea9]
[strallc:1159936] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8211b96d23]
[strallc:1159936] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f821287248f]
[strallc:1159936] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8212881d75]
[strallc:1159936] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f821b349da5]
[strallc:1159936] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f821b34a285]
[strallc:1159936] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55fe2c68980f]
[strallc:1159936] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f821b1ef1cb]
[strallc:1159936] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f821b1f5183]
[strallc:1159936] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f821b1f7093]
[strallc:1159936] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f821b1f7c57]
[strallc:1159936] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55fe2c685d5f]
[strallc:1159936] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8211029d90]
[strallc:1159936] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8211029e40]
[strallc:1159936] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55fe2c685e55]
[strallc:1159936] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 21 04:17 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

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
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000060 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000011 s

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
[Passed] (0.00812 sec)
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
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000012 s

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
[Passed] (0.00493 sec)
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
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000109 s
             total time spent:                                  0.000125 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000019 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000072 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000086 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000060 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.572812e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.72146758e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     1.72128978e-12
1.00000000e-03     8.76490047e+00     8.76490047e+00     9.12159237e-12
1.00000000e-04     8.76490047e+00     8.76490047e+00     9.03543906e-11
1.00000000e-05     8.76490047e+00     8.76490046e+00     1.62986424e-09
1.00000000e-06     8.76490047e+00     8.76490048e+00     1.40612890e-08
TachoSolver: Release
====================
[Passed] (0.0379 sec)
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
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000004 s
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
[Passed] (0.00462 sec)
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
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000009 s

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
             time for numeric factorization:                    0.000004 s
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
[Passed] (0.00406 sec)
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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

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
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.549468e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.503563e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.915009e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.510462e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.245823e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.603116e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.816955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.871707e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.714559e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     7.41184891e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     8.74855743e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     1.14437348e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.54793511e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.57567381e-09
1.00000000e-06     2.24863477e+00     2.24863478e+00     1.20709824e-08
TachoSolver: Release
====================
[Passed] (0.0198 sec)

Total Time: 0.0795 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.34 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 21 04:17 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.79e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.93e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.96e-05 sec)
[strallc:1159950] *** Process received signal ***
[strallc:1159950] Signal: Floating point exception (8)
[strallc:1159950] Signal code: Invalid floating point operation (7)
[strallc:1159950] Failing at address: 0x7f8a09148120
[strallc:1159950] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8a0e442520]
[strallc:1159950] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8a09148120]
[strallc:1159950] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8a090c8c1a]
[strallc:1159950] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8a091683e3]
[strallc:1159950] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8a08e64a13]
[strallc:1159950] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8a08f20ce5]
[strallc:1159950] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8a094f02c3]
[strallc:1159950] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8a094f97f9]
[strallc:1159950] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8a0949a628]
[strallc:1159950] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8a0949dc2d]
[strallc:1159950] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8a0949dea9]
[strallc:1159950] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8a0eaafd23]
[strallc:1159950] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8a0f53948f]
[strallc:1159950] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8a0f548d75]
[strallc:1159950] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8a17ed8da5]
[strallc:1159950] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8a17ed9285]
[strallc:1159950] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55a29e9125cb]
[strallc:1159950] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8a0f5e01cb]
[strallc:1159950] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8a0f5e6183]
[strallc:1159950] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8a0f5e8093]
[strallc:1159950] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8a0f5e8c57]
[strallc:1159950] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55a29e90229f]
[strallc:1159950] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8a0e429d90]
[strallc:1159950] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8a0e429e40]
[strallc:1159950] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55a29e902395]
[strallc:1159950] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 21 04:17 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.99e-06)

Running unit tests ...

[strallc:1159957] *** Process received signal ***
[strallc:1159957] Signal: Floating point exception (8)
[strallc:1159957] Signal code: Invalid floating point operation (7)
[strallc:1159957] Failing at address: 0x7fedc0348120
[strallc:1159957] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fedc5642520]
[strallc:1159957] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fedc0348120]
[strallc:1159957] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fedc02c8c1a]
[strallc:1159957] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fedc03683e3]
[strallc:1159957] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fedc0064a13]
[strallc:1159957] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fedc0120ce5]
[strallc:1159957] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fedc06f02c3]
[strallc:1159957] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fedc06f97f9]
[strallc:1159957] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fedc069a628]
[strallc:1159957] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fedc069dc2d]
[strallc:1159957] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7fedc069dea9]
[strallc:1159957] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7fedc5cafd23]
[strallc:1159957] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fedc673948f]
[strallc:1159957] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fedc6748d75]
[strallc:1159957] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fedcf0ccda5]
[strallc:1159957] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fedcf0cd285]
[strallc:1159957] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d41ad06828]
[strallc:1159957] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fedc67e01cb]
[strallc:1159957] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fedc67e6183]
[strallc:1159957] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fedc67e8093]
[strallc:1159957] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fedc67e8c57]
[strallc:1159957] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55d41ace8b2f]
[strallc:1159957] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fedc5629d90]
[strallc:1159957] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fedc5629e40]
[strallc:1159957] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55d41ace8c25]
[strallc:1159957] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 21 04:17 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

[strallc:1159964] *** Process received signal ***
[strallc:1159964] Signal: Floating point exception (8)
[strallc:1159964] Signal code: Invalid floating point operation (7)
[strallc:1159964] Failing at address: 0x7f78a3548120
[strallc:1159964] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f78a8e42520]
[strallc:1159964] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f78a3548120]
[strallc:1159964] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78a34c8c1a]
[strallc:1159964] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78a35683e3]
[strallc:1159964] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f78a3264a13]
[strallc:1159964] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-aqu3pva6ldpmvdmqe4owaj6rbx7ht3zg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f78a3320ce5]
[strallc:1159964] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f78a38f02c3]
[strallc:1159964] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f78a38f97f9]
[strallc:1159964] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f78a389a628]
[strallc:1159964] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f78a389dc2d]
[strallc:1159964] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-cy62n43m3ptoslifwhxm6brhxxx7pimm/lib/libnetcdf.so.19(nc__create+0x19)[0x7f78a389dea9]
[strallc:1159964] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libexodus.so.14(ex_create_int+0x83)[0x7f78a9f96d23]
[strallc:1159964] [12] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f78aa63948f]
[strallc:1159964] [13] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f78aa648d75]
[strallc:1159964] [14] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f78b315dda5]
[strallc:1159964] [15] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f78b315e285]
[strallc:1159964] [16] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5625cb0f7033]
[strallc:1159964] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f78b30031cb]
[strallc:1159964] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f78b3009183]
[strallc:1159964] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f78b300b093]
[strallc:1159964] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-k7hzo4xwi4qhi5wcs2n2latk6iu5iegg/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f78b300bc57]
[strallc:1159964] [21] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5625cb0eebef]
[strallc:1159964] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f78a8e29d90]
[strallc:1159964] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f78a8e29e40]
[strallc:1159964] [24] /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5625cb0eece5]
[strallc:1159964] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 21 04:17 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runTachoSolverUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.37e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.355e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.0347e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000084 s

ExternalInterface:: factorize time 0.000106961
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000051 s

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

tacho:: solve time (10) = 0.000271501
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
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

tacho:: solve time (10) = 0.000192898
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

ExternalInterface:: analyze time 1.3895e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.901e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000060 s

ExternalInterface:: factorize time 7.7696e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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

tacho:: solve time (10) = 0.000199979
tacho:: relative error = 3.03478e-16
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

tacho:: solve time (10) = 0.000205201
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00134 sec)

Total Time: 0.00144 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 21 04:17 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eih7o6zop6u3cksp2mmt7tpi4uo4is3h/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests
"runMeshMapUnitTests" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.55e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0143 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0067 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00287 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00113 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00538 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.32e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.31e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00351 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00339 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00328 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00122 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00375 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00345 sec)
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
        = rel_err(1, 1) = 3.33067e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -7.77156e-16) = 1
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 [FAILED]  (0.00129 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00363 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.07 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.36 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[51769,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.63 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 21 04:17 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-55kij4a/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 21 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.1e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (9e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (3e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (1e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (6e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (8e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (8.4e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (3e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (2.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.1e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.3e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.3e-05 sec)

Total Time: 0.000447 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 21 04:17 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 21 04:17 MST
