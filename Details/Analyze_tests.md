Start testing: Dec 04 04:15 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.66e-06)

Running unit tests ...

[strallc:3410212] *** Process received signal ***
[strallc:3410212] Signal: Floating point exception (8)
[strallc:3410212] Signal code: Invalid floating point operation (7)
[strallc:3410212] Failing at address: 0x7f8c16f48120
[strallc:3410212] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8c1c242520]
[strallc:3410212] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8c16f48120]
[strallc:3410212] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8c16ec8c1a]
[strallc:3410212] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8c16f683e3]
[strallc:3410212] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8c16c64a13]
[strallc:3410212] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8c16d20ce5]
[strallc:3410212] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8c172f02c3]
[strallc:3410212] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8c172f97f9]
[strallc:3410212] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8c1729a628]
[strallc:3410212] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8c1729dc2d]
[strallc:3410212] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8c1729dea9]
[strallc:3410212] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8c1c996d23]
[strallc:3410212] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8c1d38948f]
[strallc:3410212] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8c1d398d75]
[strallc:3410212] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8c25cc2da5]
[strallc:3410212] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8c25cc3285]
[strallc:3410212] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x5603ee8d1796]
[strallc:3410212] [17] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5603ee8d31ad]
[strallc:3410212] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8c1d4b91cb]
[strallc:3410212] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8c1d4bf183]
[strallc:3410212] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8c1d4c1093]
[strallc:3410212] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8c1d4c1c57]
[strallc:3410212] [22] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5603ee8a9b7f]
[strallc:3410212] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8c1c229d90]
[strallc:3410212] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8c1c229e40]
[strallc:3410212] [25] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5603ee8a9c75]
[strallc:3410212] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 04 04:15 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runBLASUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.82e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.89e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.91e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (6.72e-06 sec)
[strallc:3410219] *** Process received signal ***
[strallc:3410219] Signal: Floating point exception (8)
[strallc:3410219] Signal code: Invalid floating point operation (7)
[strallc:3410219] Failing at address: 0x7f88f1548120
[strallc:3410219] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8900442520]
[strallc:3410219] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f88f1548120]
[strallc:3410219] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f88f14c8c1a]
[strallc:3410219] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f88f15683e3]
[strallc:3410219] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f88f1264a13]
[strallc:3410219] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f88f1320ce5]
[strallc:3410219] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f88f18f02c3]
[strallc:3410219] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f88f18f97f9]
[strallc:3410219] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f88f189a628]
[strallc:3410219] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f88f189dc2d]
[strallc:3410219] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f88f189dea9]
[strallc:3410219] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8900670d23]
[strallc:3410219] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8900b0148f]
[strallc:3410219] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8900b10d75]
[strallc:3410219] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f89016a9da5]
[strallc:3410219] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f89016aa285]
[strallc:3410219] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55cc6e0f7ca8]
[strallc:3410219] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f89016761cb]
[strallc:3410219] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f890167c183]
[strallc:3410219] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f890167e093]
[strallc:3410219] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f890167ec57]
[strallc:3410219] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests(main+0x4f)[0x55cc6e0f59af]
[strallc:3410219] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8900429d90]
[strallc:3410219] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8900429e40]
[strallc:3410219] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests(_start+0x25)[0x55cc6e0f5aa5]
[strallc:3410219] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 04 04:15 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElectroThermalUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

[strallc:3410226] *** Process received signal ***
[strallc:3410226] Signal: Floating point exception (8)
[strallc:3410226] Signal code: Invalid floating point operation (7)
[strallc:3410226] Failing at address: 0x7f1d90948120
[strallc:3410226] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1d95c42520]
[strallc:3410226] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1d90948120]
[strallc:3410226] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1d908c8c1a]
[strallc:3410226] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1d909683e3]
[strallc:3410226] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1d90664a13]
[strallc:3410226] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1d90720ce5]
[strallc:3410226] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1d90cf02c3]
[strallc:3410226] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1d90cf97f9]
[strallc:3410226] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1d90c9a628]
[strallc:3410226] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1d90c9dc2d]
[strallc:3410226] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1d90c9dea9]
[strallc:3410226] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1d96396d23]
[strallc:3410226] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1d96d1a48f]
[strallc:3410226] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1d96d29d75]
[strallc:3410226] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1d9f653da5]
[strallc:3410226] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1d9f654285]
[strallc:3410226] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55c73460b712]
[strallc:3410226] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1d9f4f91cb]
[strallc:3410226] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1d9f4ff183]
[strallc:3410226] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1d9f501093]
[strallc:3410226] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1d9f501c57]
[strallc:3410226] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55c73460944f]
[strallc:3410226] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1d95c29d90]
[strallc:3410226] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1d95c29e40]
[strallc:3410226] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55c734609545]
[strallc:3410226] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 04 04:15 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.36e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000313 sec)
[strallc:3410233] *** Process received signal ***
[strallc:3410233] Signal: Floating point exception (8)
[strallc:3410233] Signal code: Invalid floating point operation (7)
[strallc:3410233] Failing at address: 0x7fa887548120
[strallc:3410233] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa88c842520]
[strallc:3410233] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa887548120]
[strallc:3410233] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa8874c8c1a]
[strallc:3410233] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa8875683e3]
[strallc:3410233] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa887264a13]
[strallc:3410233] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa887320ce5]
[strallc:3410233] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa8878f02c3]
[strallc:3410233] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa8878f97f9]
[strallc:3410233] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa88789a628]
[strallc:3410233] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa88789dc2d]
[strallc:3410233] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa88789dea9]
[strallc:3410233] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa88d396d23]
[strallc:3410233] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa88d93248f]
[strallc:3410233] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa88d941d75]
[strallc:3410233] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa89636bda5]
[strallc:3410233] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa89636c285]
[strallc:3410233] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x559f14062d6e]
[strallc:3410233] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa8963381cb]
[strallc:3410233] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa89633e183]
[strallc:3410233] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa896340093]
[strallc:3410233] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa896340c57]
[strallc:3410233] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x559f1405e8df]
[strallc:3410233] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa88c829d90]
[strallc:3410233] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa88c829e40]
[strallc:3410233] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x559f1405e9d5]
[strallc:3410233] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 04 04:15 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.37e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000181 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000123 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.25e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.03e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.28e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.99e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.05e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.16e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.15e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.53e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.77e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000196 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.47e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.9e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (7.41e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.93e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.89e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.38e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.99e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.39e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.29e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.19e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.11e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)

Total Time: 0.00243 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 04 04:15 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.41e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00023 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.9e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000193 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00149 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000157 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00149 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000141 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000389 sec)

Total Time: 0.00432 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 04 04:15 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runMaterialBasisUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.75e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000464 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.00016 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000153 sec)

Total Time: 0.00107 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 04 04:15 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runReadDataUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.75e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (8.48e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (9.5e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.93e-05 sec)
[strallc:3410261] *** Process received signal ***
[strallc:3410261] Signal: Floating point exception (8)
[strallc:3410261] Signal code: Invalid floating point operation (7)
[strallc:3410261] Failing at address: 0x7ff616b48120
[strallc:3410261] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff61be42520]
[strallc:3410261] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff616b48120]
[strallc:3410261] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff616ac8c1a]
[strallc:3410261] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff616b683e3]
[strallc:3410261] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff616864a13]
[strallc:3410261] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff616920ce5]
[strallc:3410261] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff616ef02c3]
[strallc:3410261] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff616ef97f9]
[strallc:3410261] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff616e9a628]
[strallc:3410261] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff616e9dc2d]
[strallc:3410261] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff616e9dea9]
[strallc:3410261] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff61c596d23]
[strallc:3410261] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff6256bf48f]
[strallc:3410261] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff6256ced75]
[strallc:3410261] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff62579fda5]
[strallc:3410261] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff6257a0285]
[strallc:3410261] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x564eba384927]
[strallc:3410261] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff62576c1cb]
[strallc:3410261] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff625772183]
[strallc:3410261] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff625774093]
[strallc:3410261] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff625774c57]
[strallc:3410261] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests(main+0x4f)[0x564eba38057f]
[strallc:3410261] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff61be29d90]
[strallc:3410261] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff61be29e40]
[strallc:3410261] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests(_start+0x25)[0x564eba380675]
[strallc:3410261] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 04 04:15 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:3410268] *** Process received signal ***
[strallc:3410268] Signal: Floating point exception (8)
[strallc:3410268] Signal code: Invalid floating point operation (7)
[strallc:3410268] Failing at address: 0x7fb7d7d48120
[strallc:3410268] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb7dd042520]
[strallc:3410268] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb7d7d48120]
[strallc:3410268] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb7d7cc8c1a]
[strallc:3410268] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb7d7d683e3]
[strallc:3410268] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb7d7a64a13]
[strallc:3410268] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb7d7b20ce5]
[strallc:3410268] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb7d80f02c3]
[strallc:3410268] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb7d80f97f9]
[strallc:3410268] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb7d809a628]
[strallc:3410268] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb7d809dc2d]
[strallc:3410268] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb7d809dea9]
[strallc:3410268] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb7de122d23]
[strallc:3410268] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb7de1a948f]
[strallc:3410268] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb7de1b8d75]
[strallc:3410268] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb7e6ae5da5]
[strallc:3410268] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb7e6ae6285]
[strallc:3410268] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55db98323b82]
[strallc:3410268] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb7de2b91cb]
[strallc:3410268] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb7de2bf183]
[strallc:3410268] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb7de2c1093]
[strallc:3410268] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb7de2c1c57]
[strallc:3410268] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55db983213df]
[strallc:3410268] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb7dd029d90]
[strallc:3410268] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb7dd029e40]
[strallc:3410268] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55db983214d5]
[strallc:3410268] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 04 04:15 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElementUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.72e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.29e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.95e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.22e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.4e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.97e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.27e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.32e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.38e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (4.03e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.37e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.67e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.03e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (7.24e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000244 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000252 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2.31e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.55e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.67e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (5.16e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.05e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000186 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.66e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.1e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.56e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.32e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.99e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.09e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (8.11e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.76e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.76e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.19e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.29e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.19e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.68e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.86e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.27e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (2e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.13e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.23e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.01e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.35e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.76e-05 sec)
[strallc:3410275] *** Process received signal ***
[strallc:3410275] Signal: Floating point exception (8)
[strallc:3410275] Signal code: Invalid floating point operation (7)
[strallc:3410275] Failing at address: 0x7efe13b48120
[strallc:3410275] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efe21e42520]
[strallc:3410275] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efe13b48120]
[strallc:3410275] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efe13ac8c1a]
[strallc:3410275] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efe13b683e3]
[strallc:3410275] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efe13864a13]
[strallc:3410275] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efe13920ce5]
[strallc:3410275] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efe13eb52c3]
[strallc:3410275] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efe13ebe7f9]
[strallc:3410275] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efe13e5f628]
[strallc:3410275] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efe13e62c2d]
[strallc:3410275] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7efe13e62ea9]
[strallc:3410275] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7efe22470d23]
[strallc:3410275] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efe229aa48f]
[strallc:3410275] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efe229b9d75]
[strallc:3410275] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efe22d40da5]
[strallc:3410275] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efe22d41285]
[strallc:3410275] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f4d031a9a8]
[strallc:3410275] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efe22be61cb]
[strallc:3410275] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efe22bec183]
[strallc:3410275] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efe22bee093]
[strallc:3410275] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efe22beec57]
[strallc:3410275] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests(main+0x4f)[0x55f4d02f0e9f]
[strallc:3410275] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efe21e29d90]
[strallc:3410275] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efe21e29e40]
[strallc:3410275] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests(_start+0x25)[0x55f4d02f0f95]
[strallc:3410275] *** End of error message ***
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
"runElementUnitTests" end time: Dec 04 04:15 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.19e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000698 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000169 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.96e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.85e-05 sec)

Total Time: 0.00113 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 04 04:15 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runTensorNormUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000357 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000132 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.000738 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 04 04:15 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.02e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.14e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.32e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.55e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.16e-06 sec)

Total Time: 0.000126 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 04 04:15 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runThermostaticUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.27e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000182 sec)
[strallc:3410303] *** Process received signal ***
[strallc:3410303] Signal: Floating point exception (8)
[strallc:3410303] Signal code: Invalid floating point operation (7)
[strallc:3410303] Failing at address: 0x7fb5c0948120
[strallc:3410303] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb5c5c42520]
[strallc:3410303] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb5c0948120]
[strallc:3410303] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb5c08c8c1a]
[strallc:3410303] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb5c09683e3]
[strallc:3410303] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb5c0664a13]
[strallc:3410303] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb5c0720ce5]
[strallc:3410303] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb5c0cf02c3]
[strallc:3410303] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb5c0cf97f9]
[strallc:3410303] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb5c0c9a628]
[strallc:3410303] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb5c0c9dc2d]
[strallc:3410303] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb5c0c9dea9]
[strallc:3410303] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb5c6396d23]
[strallc:3410303] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb5c6d2048f]
[strallc:3410303] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb5c6d2fd75]
[strallc:3410303] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb5cf65ada5]
[strallc:3410303] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb5cf65b285]
[strallc:3410303] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55cd091dfc78]
[strallc:3410303] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb5cf5001cb]
[strallc:3410303] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb5cf506183]
[strallc:3410303] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb5cf508093]
[strallc:3410303] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb5cf508c57]
[strallc:3410303] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55cd091cf1ef]
[strallc:3410303] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb5c5c29d90]
[strallc:3410303] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb5c5c29e40]
[strallc:3410303] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55cd091cf2e5]
[strallc:3410303] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 04 04:15 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElastostaticUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

[strallc:3410310] *** Process received signal ***
[strallc:3410310] Signal: Floating point exception (8)
[strallc:3410310] Signal code: Invalid floating point operation (7)
[strallc:3410310] Failing at address: 0x7fcf61348120
[strallc:3410310] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcf66642520]
[strallc:3410310] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcf61348120]
[strallc:3410310] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcf612c8c1a]
[strallc:3410310] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcf613683e3]
[strallc:3410310] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcf61064a13]
[strallc:3410310] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcf61120ce5]
[strallc:3410310] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcf616f02c3]
[strallc:3410310] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcf616f97f9]
[strallc:3410310] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcf6169a628]
[strallc:3410310] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcf6169dc2d]
[strallc:3410310] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcf6169dea9]
[strallc:3410310] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcf67714d23]
[strallc:3410310] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcf6779b48f]
[strallc:3410310] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcf677aad75]
[strallc:3410310] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcf701beda5]
[strallc:3410310] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcf701bf285]
[strallc:3410310] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5645155de323]
[strallc:3410310] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcf7018b1cb]
[strallc:3410310] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcf70191183]
[strallc:3410310] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcf70193093]
[strallc:3410310] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcf70193c57]
[strallc:3410310] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5645155ce11f]
[strallc:3410310] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcf66629d90]
[strallc:3410310] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcf66629e40]
[strallc:3410310] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5645155ce215]
[strallc:3410310] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 04 04:15 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

[strallc:3410317] *** Process received signal ***
[strallc:3410317] Signal: Floating point exception (8)
[strallc:3410317] Signal code: Invalid floating point operation (7)
[strallc:3410317] Failing at address: 0x7f06f8548120
[strallc:3410317] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f06fd842520]
[strallc:3410317] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f06f8548120]
[strallc:3410317] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f06f84c8c1a]
[strallc:3410317] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f06f85683e3]
[strallc:3410317] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f06f8264a13]
[strallc:3410317] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f06f8320ce5]
[strallc:3410317] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f06f88f02c3]
[strallc:3410317] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f06f88f97f9]
[strallc:3410317] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f06f889a628]
[strallc:3410317] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f06f889dc2d]
[strallc:3410317] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f06f889dea9]
[strallc:3410317] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f06fe90ed23]
[strallc:3410317] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f06fe99548f]
[strallc:3410317] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f06fe9a4d75]
[strallc:3410317] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f07073b4da5]
[strallc:3410317] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f07073b5285]
[strallc:3410317] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55af195be273]
[strallc:3410317] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f07073811cb]
[strallc:3410317] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0707387183]
[strallc:3410317] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0707389093]
[strallc:3410317] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0707389c57]
[strallc:3410317] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55af195a995f]
[strallc:3410317] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f06fd829d90]
[strallc:3410317] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f06fd829e40]
[strallc:3410317] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55af195a9a55]
[strallc:3410317] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 04 04:15 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runThermoelasticUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.29e-06)

Running unit tests ...

[strallc:3410324] *** Process received signal ***
[strallc:3410324] Signal: Floating point exception (8)
[strallc:3410324] Signal code: Invalid floating point operation (7)
[strallc:3410324] Failing at address: 0x7fb687548120
[strallc:3410324] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb68c842520]
[strallc:3410324] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb687548120]
[strallc:3410324] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb6874c8c1a]
[strallc:3410324] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb6875683e3]
[strallc:3410324] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb687264a13]
[strallc:3410324] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb687320ce5]
[strallc:3410324] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb6878f02c3]
[strallc:3410324] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb6878f97f9]
[strallc:3410324] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb68789a628]
[strallc:3410324] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb68789dc2d]
[strallc:3410324] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb68789dea9]
[strallc:3410324] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb68cf96d23]
[strallc:3410324] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb68d92048f]
[strallc:3410324] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb68d92fd75]
[strallc:3410324] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fb696261540]
[strallc:3410324] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55aff7392c89]
[strallc:3410324] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb6961091cb]
[strallc:3410324] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb69610f183]
[strallc:3410324] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb696111093]
[strallc:3410324] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb696111c57]
[strallc:3410324] [20] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55aff738f90f]
[strallc:3410324] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb68c829d90]
[strallc:3410324] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb68c829e40]
[strallc:3410324] [23] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55aff738fa05]
[strallc:3410324] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 04 04:15 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runAugLagStressUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.04e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (6.86e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.1e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.75e-05 sec)
[strallc:3410331] *** Process received signal ***
[strallc:3410331] Signal: Floating point exception (8)
[strallc:3410331] Signal code: Invalid floating point operation (7)
[strallc:3410331] Failing at address: 0x7fe88db48120
[strallc:3410331] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe893442520]
[strallc:3410331] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe88db48120]
[strallc:3410331] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe88dac8c1a]
[strallc:3410331] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe88db683e3]
[strallc:3410331] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe88d864a13]
[strallc:3410331] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe88d920ce5]
[strallc:3410331] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe88def02c3]
[strallc:3410331] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe88def97f9]
[strallc:3410331] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe88de9a628]
[strallc:3410331] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe88de9dc2d]
[strallc:3410331] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe88de9dea9]
[strallc:3410331] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe893f96d23]
[strallc:3410331] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe89d4c548f]
[strallc:3410331] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe89d4d4d75]
[strallc:3410331] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe89d5a5da5]
[strallc:3410331] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe89d5a6285]
[strallc:3410331] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x555a678c1138]
[strallc:3410331] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe89d5721cb]
[strallc:3410331] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe89d578183]
[strallc:3410331] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe89d57a093]
[strallc:3410331] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe89d57ac57]
[strallc:3410331] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests(main+0x4f)[0x555a678b779f]
[strallc:3410331] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe893429d90]
[strallc:3410331] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe893429e40]
[strallc:3410331] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests(_start+0x25)[0x555a678b7895]
[strallc:3410331] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 04 04:15 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElectrostaticsUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

[strallc:3410338] *** Process received signal ***
[strallc:3410338] Signal: Floating point exception (8)
[strallc:3410338] Signal code: Invalid floating point operation (7)
[strallc:3410338] Failing at address: 0x7fbec1548120
[strallc:3410338] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbec6842520]
[strallc:3410338] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbec1548120]
[strallc:3410338] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbec14c8c1a]
[strallc:3410338] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbec15683e3]
[strallc:3410338] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbec1264a13]
[strallc:3410338] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbec1320ce5]
[strallc:3410338] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbec18f02c3]
[strallc:3410338] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbec18f97f9]
[strallc:3410338] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbec189a628]
[strallc:3410338] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbec189dc2d]
[strallc:3410338] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbec189dea9]
[strallc:3410338] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbec7396d23]
[strallc:3410338] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbed02a048f]
[strallc:3410338] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbed02afd75]
[strallc:3410338] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbed0380da5]
[strallc:3410338] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbed0381285]
[strallc:3410338] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55573e05b748]
[strallc:3410338] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbed034d1cb]
[strallc:3410338] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbed0353183]
[strallc:3410338] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbed0355093]
[strallc:3410338] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbed0355c57]
[strallc:3410338] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55573e05690f]
[strallc:3410338] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbec6829d90]
[strallc:3410338] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbec6829e40]
[strallc:3410338] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55573e056a05]
[strallc:3410338] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 04 04:15 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElectroelasticUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.24e-06)

Running unit tests ...

[strallc:3410345] *** Process received signal ***
[strallc:3410345] Signal: Floating point exception (8)
[strallc:3410345] Signal code: Invalid floating point operation (7)
[strallc:3410345] Failing at address: 0x7f93bd348120
[strallc:3410345] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f93c2642520]
[strallc:3410345] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f93bd348120]
[strallc:3410345] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f93bd2c8c1a]
[strallc:3410345] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f93bd3683e3]
[strallc:3410345] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f93bd064a13]
[strallc:3410345] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f93bd120ce5]
[strallc:3410345] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f93bd6f02c3]
[strallc:3410345] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f93bd6f97f9]
[strallc:3410345] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f93bd69a628]
[strallc:3410345] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f93bd69dc2d]
[strallc:3410345] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f93bd69dea9]
[strallc:3410345] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f93c2d96d23]
[strallc:3410345] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f93c376648f]
[strallc:3410345] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f93c3775d75]
[strallc:3410345] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f93cc09fda5]
[strallc:3410345] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f93cc0a0285]
[strallc:3410345] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5555cc706ed3]
[strallc:3410345] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f93c38b91cb]
[strallc:3410345] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f93c38bf183]
[strallc:3410345] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f93c38c1093]
[strallc:3410345] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f93c38c1c57]
[strallc:3410345] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5555cc704f5f]
[strallc:3410345] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f93c2629d90]
[strallc:3410345] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f93c2629e40]
[strallc:3410345] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5555cc705055]
[strallc:3410345] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 04 04:15 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

[strallc:3410352] *** Process received signal ***
[strallc:3410352] Signal: Floating point exception (8)
[strallc:3410352] Signal code: Invalid floating point operation (7)
[strallc:3410352] Failing at address: 0x7f6ff2b48120
[strallc:3410352] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6ff7e42520]
[strallc:3410352] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6ff2b48120]
[strallc:3410352] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6ff2ac8c1a]
[strallc:3410352] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6ff2b683e3]
[strallc:3410352] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6ff2864a13]
[strallc:3410352] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6ff2920ce5]
[strallc:3410352] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6ff2ef02c3]
[strallc:3410352] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6ff2ef97f9]
[strallc:3410352] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6ff2e9a628]
[strallc:3410352] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6ff2e9dc2d]
[strallc:3410352] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6ff2e9dea9]
[strallc:3410352] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6ff8f07d23]
[strallc:3410352] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6ff8f8948f]
[strallc:3410352] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6ff8f98d75]
[strallc:3410352] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f70018c6540]
[strallc:3410352] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55e366e1d562]
[strallc:3410352] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6ff90b91cb]
[strallc:3410352] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6ff90bf183]
[strallc:3410352] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6ff90c1093]
[strallc:3410352] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6ff90c1c57]
[strallc:3410352] [20] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55e366e1b84f]
[strallc:3410352] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6ff7e29d90]
[strallc:3410352] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6ff7e29e40]
[strallc:3410352] [23] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55e366e1b945]
[strallc:3410352] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 04 04:15 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.38e-06)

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
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000039 s

TachoSolver: Release
====================
[Passed] (0.000714 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000175 sec)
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
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000005 s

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
[Passed] (0.000146 sec)
[strallc:3410359] *** Process received signal ***
[strallc:3410359] Signal: Floating point exception (8)
[strallc:3410359] Signal code: Invalid floating point operation (7)
[strallc:3410359] Failing at address: 0x7fec1d948120
[strallc:3410359] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fec22e42520]
[strallc:3410359] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fec1d948120]
[strallc:3410359] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fec1d8c8c1a]
[strallc:3410359] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fec1d9683e3]
[strallc:3410359] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fec1d664a13]
[strallc:3410359] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fec1d720ce5]
[strallc:3410359] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fec1dcf02c3]
[strallc:3410359] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fec1dcf97f9]
[strallc:3410359] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fec1dc9a628]
[strallc:3410359] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fec1dc9dc2d]
[strallc:3410359] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fec1dc9dea9]
[strallc:3410359] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fec234afd23]
[strallc:3410359] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fec23f7848f]
[strallc:3410359] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fec23f87d75]
[strallc:3410359] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fec2d480da5]
[strallc:3410359] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fec2d481285]
[strallc:3410359] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x562af077db56]
[strallc:3410359] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fec23fe01cb]
[strallc:3410359] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fec23fe6183]
[strallc:3410359] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fec23fe8093]
[strallc:3410359] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fec23fe8c57]
[strallc:3410359] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x562af076ffff]
[strallc:3410359] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fec22e29d90]
[strallc:3410359] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fec22e29e40]
[strallc:3410359] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x562af07700f5]
[strallc:3410359] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 04 04:15 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.4e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000287 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (8.04e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000137 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (5.8e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.31e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (3.13e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (3.03e-05 sec)
[strallc:3410366] *** Process received signal ***
[strallc:3410366] Signal: Floating point exception (8)
[strallc:3410366] Signal code: Invalid floating point operation (7)
[strallc:3410366] Failing at address: 0x7f7c6bd48120
[strallc:3410366] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7c71642520]
[strallc:3410366] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7c6bd48120]
[strallc:3410366] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7c6bcc8c1a]
[strallc:3410366] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7c6bd683e3]
[strallc:3410366] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7c6ba64a13]
[strallc:3410366] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7c6bb20ce5]
[strallc:3410366] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7c6c0f02c3]
[strallc:3410366] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7c6c0f97f9]
[strallc:3410366] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7c6c09a628]
[strallc:3410366] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7c6c09dc2d]
[strallc:3410366] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7c6c09dea9]
[strallc:3410366] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7c71d96d23]
[strallc:3410366] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7c72e5148f]
[strallc:3410366] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7c72e60d75]
[strallc:3410366] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7c7b6eeda5]
[strallc:3410366] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7c7b6ef285]
[strallc:3410366] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c22d12bca8]
[strallc:3410366] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7c72eb91cb]
[strallc:3410366] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7c72ebf183]
[strallc:3410366] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7c72ec1093]
[strallc:3410366] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7c72ec1c57]
[strallc:3410366] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55c22d122e1f]
[strallc:3410366] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7c71629d90]
[strallc:3410366] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7c71629e40]
[strallc:3410366] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55c22d122f15]
[strallc:3410366] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 04 04:15 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:3410373] *** Process received signal ***
[strallc:3410373] Signal: Floating point exception (8)
[strallc:3410373] Signal code: Invalid floating point operation (7)
[strallc:3410373] Failing at address: 0x7f95ea348120
[strallc:3410373] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f95efc42520]
[strallc:3410373] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f95ea348120]
[strallc:3410373] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f95ea2c8c1a]
[strallc:3410373] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f95ea3683e3]
[strallc:3410373] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f95ea064a13]
[strallc:3410373] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f95ea120ce5]
[strallc:3410373] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95ea6f02c3]
[strallc:3410373] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95ea6f97f9]
[strallc:3410373] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f95ea69a628]
[strallc:3410373] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f95ea69dc2d]
[strallc:3410373] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f95ea69dea9]
[strallc:3410373] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f95f0396d23]
[strallc:3410373] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f95f0d2048f]
[strallc:3410373] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f95f0d2fd75]
[strallc:3410373] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f95f9d26da5]
[strallc:3410373] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f95f9d27285]
[strallc:3410373] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5625c196980f]
[strallc:3410373] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95f9cf31cb]
[strallc:3410373] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f95f9cf9183]
[strallc:3410373] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f95f9cfb093]
[strallc:3410373] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f95f9cfbc57]
[strallc:3410373] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5625c1965d5f]
[strallc:3410373] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f95efc29d90]
[strallc:3410373] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f95efc29e40]
[strallc:3410373] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5625c1965e55]
[strallc:3410373] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 04 04:15 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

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
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000010 s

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
[Passed] (0.00778 sec)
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
[Passed] (0.0041 sec)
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
             time for numeric factorization:                    0.000104 s
             total time spent:                                  0.000119 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000041 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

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

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.000091 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000083 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000019 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000021 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000064 s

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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000030 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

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
[Passed] (0.0404 sec)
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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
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

TachoSolver: Release
====================
[Passed] (0.00455 sec)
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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.00408 sec)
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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000020 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.915009e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.603116e-12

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
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.816955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.871707e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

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
[Passed] (0.0196 sec)

Total Time: 0.0806 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 04 04:15 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.09e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.65e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.01e-05 sec)
[strallc:3410387] *** Process received signal ***
[strallc:3410387] Signal: Floating point exception (8)
[strallc:3410387] Signal code: Invalid floating point operation (7)
[strallc:3410387] Failing at address: 0x7efdeb548120
[strallc:3410387] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efdf0842520]
[strallc:3410387] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efdeb548120]
[strallc:3410387] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efdeb4c8c1a]
[strallc:3410387] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efdeb5683e3]
[strallc:3410387] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efdeb264a13]
[strallc:3410387] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efdeb320ce5]
[strallc:3410387] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efdeb8f02c3]
[strallc:3410387] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efdeb8f97f9]
[strallc:3410387] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efdeb89a628]
[strallc:3410387] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efdeb89dc2d]
[strallc:3410387] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7efdeb89dea9]
[strallc:3410387] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7efdf0eafd23]
[strallc:3410387] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efdf193948f]
[strallc:3410387] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efdf1948d75]
[strallc:3410387] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efdfa1e1da5]
[strallc:3410387] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efdfa1e2285]
[strallc:3410387] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x557b0574a74b]
[strallc:3410387] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efdf19e01cb]
[strallc:3410387] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efdf19e6183]
[strallc:3410387] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efdf19e8093]
[strallc:3410387] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efdf19e8c57]
[strallc:3410387] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x557b0573a29f]
[strallc:3410387] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efdf0829d90]
[strallc:3410387] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efdf0829e40]
[strallc:3410387] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x557b0573a395]
[strallc:3410387] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 04 04:15 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.94e-06)

Running unit tests ...

[strallc:3410394] *** Process received signal ***
[strallc:3410394] Signal: Floating point exception (8)
[strallc:3410394] Signal code: Invalid floating point operation (7)
[strallc:3410394] Failing at address: 0x7f7ef9d48120
[strallc:3410394] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7eff042520]
[strallc:3410394] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7ef9d48120]
[strallc:3410394] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7ef9cc8c1a]
[strallc:3410394] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7ef9d683e3]
[strallc:3410394] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7ef9a64a13]
[strallc:3410394] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7ef9b20ce5]
[strallc:3410394] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7efa0f02c3]
[strallc:3410394] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7efa0f97f9]
[strallc:3410394] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7efa09a628]
[strallc:3410394] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7efa09dc2d]
[strallc:3410394] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7efa09dea9]
[strallc:3410394] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7eff6afd23]
[strallc:3410394] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7f0013948f]
[strallc:3410394] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7f00148d75]
[strallc:3410394] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7f089d2da5]
[strallc:3410394] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7f089d3285]
[strallc:3410394] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x555cdb240888]
[strallc:3410394] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7f001e01cb]
[strallc:3410394] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7f001e6183]
[strallc:3410394] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7f001e8093]
[strallc:3410394] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7f001e8c57]
[strallc:3410394] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x555cdb222aef]
[strallc:3410394] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7eff029d90]
[strallc:3410394] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7eff029e40]
[strallc:3410394] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x555cdb222be5]
[strallc:3410394] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 04 04:15 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.1e-06)

Running unit tests ...

[strallc:3410401] *** Process received signal ***
[strallc:3410401] Signal: Floating point exception (8)
[strallc:3410401] Signal code: Invalid floating point operation (7)
[strallc:3410401] Failing at address: 0x7fc83d548120
[strallc:3410401] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc842e42520]
[strallc:3410401] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc83d548120]
[strallc:3410401] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc83d4c8c1a]
[strallc:3410401] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc83d5683e3]
[strallc:3410401] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc83d264a13]
[strallc:3410401] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc83d320ce5]
[strallc:3410401] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc83d8f02c3]
[strallc:3410401] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc83d8f97f9]
[strallc:3410401] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc83d89a628]
[strallc:3410401] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc83d89dc2d]
[strallc:3410401] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc83d89dea9]
[strallc:3410401] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc843f96d23]
[strallc:3410401] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc84461a48f]
[strallc:3410401] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc844629d75]
[strallc:3410401] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc84d050da5]
[strallc:3410401] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc84d051285]
[strallc:3410401] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5606a9af5033]
[strallc:3410401] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc84cef61cb]
[strallc:3410401] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc84cefc183]
[strallc:3410401] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc84cefe093]
[strallc:3410401] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc84cefec57]
[strallc:3410401] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5606a9aecbef]
[strallc:3410401] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc842e29d90]
[strallc:3410401] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc842e29e40]
[strallc:3410401] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5606a9aecce5]
[strallc:3410401] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 04 04:15 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runTachoSolverUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.43e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.3891e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 4.91e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000078 s

ExternalInterface:: factorize time 0.00010116
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.00027657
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000222343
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

ExternalInterface:: analyze time 1.4253e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.832e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000049 s

ExternalInterface:: factorize time 6.8932e-05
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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

tacho:: solve time (10) = 0.000227407
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000008 s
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

tacho:: solve time (10) = 0.000188482
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0014 sec)

Total Time: 0.00149 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 04 04:15 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runMeshMapUnitTests" start time: Dec 04 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.61e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0148 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00685 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00284 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00118 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00524 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.46e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (4.4e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00355 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00341 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00323 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00126 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00363 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00349 sec)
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
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00364 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.13 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.43 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[28881,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.69 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 04 04:16 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 04 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000119 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.6e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000644 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 04 04:16 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 04 04:16 MST
