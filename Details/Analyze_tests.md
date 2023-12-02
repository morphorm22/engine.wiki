Start testing: Dec 02 04:12 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.25e-06)

Running unit tests ...

[strallc:176308] *** Process received signal ***
[strallc:176308] Signal: Floating point exception (8)
[strallc:176308] Signal code: Invalid floating point operation (7)
[strallc:176308] Failing at address: 0x7f028f548120
[strallc:176308] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0294842520]
[strallc:176308] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f028f548120]
[strallc:176308] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f028f4c8c1a]
[strallc:176308] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f028f5683e3]
[strallc:176308] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f028f264a13]
[strallc:176308] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f028f320ce5]
[strallc:176308] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f028f8f02c3]
[strallc:176308] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f028f8f97f9]
[strallc:176308] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f028f89a628]
[strallc:176308] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f028f89dc2d]
[strallc:176308] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f028f89dea9]
[strallc:176308] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0294f96d23]
[strallc:176308] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f029594048f]
[strallc:176308] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f029594fd75]
[strallc:176308] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f029e28bda5]
[strallc:176308] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f029e28c285]
[strallc:176308] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55c6f455f796]
[strallc:176308] [17] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55c6f45611ad]
[strallc:176308] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f029e1311cb]
[strallc:176308] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f029e137183]
[strallc:176308] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f029e139093]
[strallc:176308] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f029e139c57]
[strallc:176308] [22] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55c6f4537b7f]
[strallc:176308] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0294829d90]
[strallc:176308] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0294829e40]
[strallc:176308] [25] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55c6f4537c75]
[strallc:176308] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 02 04:12 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runBLASUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.78e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.94e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (3.14e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (2.21e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (1.04e-05 sec)
[strallc:176315] *** Process received signal ***
[strallc:176315] Signal: Floating point exception (8)
[strallc:176315] Signal code: Invalid floating point operation (7)
[strallc:176315] Failing at address: 0x7fb779548120
[strallc:176315] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb788242520]
[strallc:176315] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb779548120]
[strallc:176315] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb7794c8c1a]
[strallc:176315] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb7795683e3]
[strallc:176315] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb779264a13]
[strallc:176315] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb779320ce5]
[strallc:176315] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb7798b52c3]
[strallc:176315] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb7798be7f9]
[strallc:176315] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb77985f628]
[strallc:176315] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb779862c2d]
[strallc:176315] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb779862ea9]
[strallc:176315] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb78884ed23]
[strallc:176315] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb78942748f]
[strallc:176315] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb789436d75]
[strallc:176315] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb789507da5]
[strallc:176315] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb789508285]
[strallc:176315] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x557c5a948ca8]
[strallc:176315] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb7894d41cb]
[strallc:176315] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb7894da183]
[strallc:176315] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb7894dc093]
[strallc:176315] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb7894dcc57]
[strallc:176315] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests(main+0x4f)[0x557c5a9469af]
[strallc:176315] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb788229d90]
[strallc:176315] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb788229e40]
[strallc:176315] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BLASUnitTests(_start+0x25)[0x557c5a946aa5]
[strallc:176315] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 02 04:12 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElectroThermalUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

[strallc:176322] *** Process received signal ***
[strallc:176322] Signal: Floating point exception (8)
[strallc:176322] Signal code: Invalid floating point operation (7)
[strallc:176322] Failing at address: 0x7f6816348120
[strallc:176322] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f681b642520]
[strallc:176322] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6816348120]
[strallc:176322] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f68162c8c1a]
[strallc:176322] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f68163683e3]
[strallc:176322] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6816064a13]
[strallc:176322] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6816120ce5]
[strallc:176322] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f68166f02c3]
[strallc:176322] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f68166f97f9]
[strallc:176322] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f681669a628]
[strallc:176322] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f681669dc2d]
[strallc:176322] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f681669dea9]
[strallc:176322] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f681c173d23]
[strallc:176322] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f681c1e848f]
[strallc:176322] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f681c1f7d75]
[strallc:176322] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f682510eda5]
[strallc:176322] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f682510f285]
[strallc:176322] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5615da010712]
[strallc:176322] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f68250db1cb]
[strallc:176322] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f68250e1183]
[strallc:176322] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f68250e3093]
[strallc:176322] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f68250e3c57]
[strallc:176322] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5615da00e44f]
[strallc:176322] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f681b629d90]
[strallc:176322] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f681b629e40]
[strallc:176322] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5615da00e545]
[strallc:176322] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 02 04:12 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.08e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000331 sec)
[strallc:176329] *** Process received signal ***
[strallc:176329] Signal: Floating point exception (8)
[strallc:176329] Signal code: Invalid floating point operation (7)
[strallc:176329] Failing at address: 0x7fadcc548120
[strallc:176329] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fadd1842520]
[strallc:176329] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fadcc548120]
[strallc:176329] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fadcc4c8c1a]
[strallc:176329] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fadcc5683e3]
[strallc:176329] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fadcc264a13]
[strallc:176329] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fadcc320ce5]
[strallc:176329] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fadcc8f02c3]
[strallc:176329] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fadcc8f97f9]
[strallc:176329] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fadcc89a628]
[strallc:176329] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fadcc89dc2d]
[strallc:176329] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fadcc89dea9]
[strallc:176329] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fadd1f96d23]
[strallc:176329] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fadd296a48f]
[strallc:176329] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fadd2979d75]
[strallc:176329] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7faddb2b2da5]
[strallc:176329] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faddb2b3285]
[strallc:176329] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55b8db903d6e]
[strallc:176329] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fadd2ab91cb]
[strallc:176329] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fadd2abf183]
[strallc:176329] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fadd2ac1093]
[strallc:176329] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fadd2ac1c57]
[strallc:176329] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55b8db8ff8df]
[strallc:176329] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fadd1829d90]
[strallc:176329] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fadd1829e40]
[strallc:176329] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55b8db8ff9d5]
[strallc:176329] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 02 04:12 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.82e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000133 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.4e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.83e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.75e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.39e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.19e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.17e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.24e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.63e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.38e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000108 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.14e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.62e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.48e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.76e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.39e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)

Total Time: 0.00145 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 02 04:12 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000242 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.05e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000192 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00149 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000156 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00152 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000142 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000367 sec)

Total Time: 0.0043 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 02 04:12 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runMaterialBasisUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.4e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000462 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000161 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000151 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000154 sec)

Total Time: 0.0011 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 02 04:12 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runReadDataUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.83e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.19e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (6.32e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.41e-05 sec)
[strallc:176357] *** Process received signal ***
[strallc:176357] Signal: Floating point exception (8)
[strallc:176357] Signal code: Invalid floating point operation (7)
[strallc:176357] Failing at address: 0x7f2501148120
[strallc:176357] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2506442520]
[strallc:176357] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2501148120]
[strallc:176357] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f25010c8c1a]
[strallc:176357] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f25011683e3]
[strallc:176357] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2500e64a13]
[strallc:176357] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2500f20ce5]
[strallc:176357] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f25014f02c3]
[strallc:176357] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f25014f97f9]
[strallc:176357] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f250149a628]
[strallc:176357] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f250149dc2d]
[strallc:176357] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f250149dea9]
[strallc:176357] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2506f73d23]
[strallc:176357] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2506fe848f]
[strallc:176357] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2506ff7d75]
[strallc:176357] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f250fdebda5]
[strallc:176357] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f250fdec285]
[strallc:176357] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x564cc5f25927]
[strallc:176357] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f250fdb81cb]
[strallc:176357] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f250fdbe183]
[strallc:176357] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f250fdc0093]
[strallc:176357] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f250fdc0c57]
[strallc:176357] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests(main+0x4f)[0x564cc5f2157f]
[strallc:176357] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2506429d90]
[strallc:176357] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2506429e40]
[strallc:176357] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ReadDataUnitTests(_start+0x25)[0x564cc5f21675]
[strallc:176357] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 02 04:12 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:176364] *** Process received signal ***
[strallc:176364] Signal: Floating point exception (8)
[strallc:176364] Signal code: Invalid floating point operation (7)
[strallc:176364] Failing at address: 0x7f222a748120
[strallc:176364] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f222fa42520]
[strallc:176364] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f222a748120]
[strallc:176364] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f222a6c8c1a]
[strallc:176364] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f222a7683e3]
[strallc:176364] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f222a464a13]
[strallc:176364] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f222a520ce5]
[strallc:176364] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f222aaf02c3]
[strallc:176364] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f222aaf97f9]
[strallc:176364] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f222aa9a628]
[strallc:176364] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f222aa9dc2d]
[strallc:176364] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f222aa9dea9]
[strallc:176364] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2230b07d23]
[strallc:176364] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2230b8948f]
[strallc:176364] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2230b98d75]
[strallc:176364] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f22394c6da5]
[strallc:176364] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f22394c7285]
[strallc:176364] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x561e64532b82]
[strallc:176364] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2230cb91cb]
[strallc:176364] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2230cbf183]
[strallc:176364] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2230cc1093]
[strallc:176364] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2230cc1c57]
[strallc:176364] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x561e645303df]
[strallc:176364] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f222fa29d90]
[strallc:176364] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f222fa29e40]
[strallc:176364] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x561e645304d5]
[strallc:176364] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 02 04:12 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElementUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.28e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.94e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.9e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.97e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.03e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.25e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.49e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.42e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.89e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.44e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.84e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.25e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.2e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.00018 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000184 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.52e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.14e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.96e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.93e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.1e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000133 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.61e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.24e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (4.01e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.59e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.83e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.18e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.06e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.73e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.08e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.76e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.2e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.35e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.95e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.31e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.49e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.07e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.04e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.46e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.01e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.93e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.46e-05 sec)
[strallc:176371] *** Process received signal ***
[strallc:176371] Signal: Floating point exception (8)
[strallc:176371] Signal code: Invalid floating point operation (7)
[strallc:176371] Failing at address: 0x7f7b06b48120
[strallc:176371] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7b14e42520]
[strallc:176371] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7b06b48120]
[strallc:176371] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7b06ac8c1a]
[strallc:176371] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7b06b683e3]
[strallc:176371] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7b06864a13]
[strallc:176371] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7b06920ce5]
[strallc:176371] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7b06eb52c3]
[strallc:176371] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7b06ebe7f9]
[strallc:176371] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7b06e5f628]
[strallc:176371] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7b06e62c2d]
[strallc:176371] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7b06e62ea9]
[strallc:176371] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7b154afd23]
[strallc:176371] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7b159aa48f]
[strallc:176371] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7b159b9d75]
[strallc:176371] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7b15c59da5]
[strallc:176371] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7b15c5a285]
[strallc:176371] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559ae2ba69a8]
[strallc:176371] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7b15aff1cb]
[strallc:176371] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7b15b05183]
[strallc:176371] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7b15b07093]
[strallc:176371] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7b15b07c57]
[strallc:176371] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests(main+0x4f)[0x559ae2b7ce9f]
[strallc:176371] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7b14e29d90]
[strallc:176371] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7b14e29e40]
[strallc:176371] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElementUnitTests(_start+0x25)[0x559ae2b7cf95]
[strallc:176371] *** End of error message ***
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
"runElementUnitTests" end time: Dec 02 04:12 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000742 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000169 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.55e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.7e-05 sec)

Total Time: 0.00115 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 02 04:12 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runTensorNormUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000283 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (9.18e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (7.27e-05 sec)

Total Time: 0.000557 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 02 04:12 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.65e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.27e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.06e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.34e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.15e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.08e-06 sec)

Total Time: 0.000118 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 02 04:12 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runThermostaticUnitTests" start time: Dec 02 04:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.33e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000223 sec)
[strallc:176399] *** Process received signal ***
[strallc:176399] Signal: Floating point exception (8)
[strallc:176399] Signal code: Invalid floating point operation (7)
[strallc:176399] Failing at address: 0x7f213c948120
[strallc:176399] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2141c42520]
[strallc:176399] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f213c948120]
[strallc:176399] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f213c8c8c1a]
[strallc:176399] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f213c9683e3]
[strallc:176399] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f213c664a13]
[strallc:176399] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f213c720ce5]
[strallc:176399] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f213ccf02c3]
[strallc:176399] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f213ccf97f9]
[strallc:176399] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f213cc9a628]
[strallc:176399] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f213cc9dc2d]
[strallc:176399] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f213cc9dea9]
[strallc:176399] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2142396d23]
[strallc:176399] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2142d4048f]
[strallc:176399] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2142d4fd75]
[strallc:176399] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f214b699da5]
[strallc:176399] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f214b69a285]
[strallc:176399] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559047f17c78]
[strallc:176399] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f214b53f1cb]
[strallc:176399] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f214b545183]
[strallc:176399] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f214b547093]
[strallc:176399] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f214b547c57]
[strallc:176399] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests(main+0x4f)[0x559047f071ef]
[strallc:176399] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2141c29d90]
[strallc:176399] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2141c29e40]
[strallc:176399] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermostaticUnitTests(_start+0x25)[0x559047f072e5]
[strallc:176399] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 02 04:13 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElastostaticUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.12e-06)

Running unit tests ...

[strallc:176406] *** Process received signal ***
[strallc:176406] Signal: Floating point exception (8)
[strallc:176406] Signal code: Invalid floating point operation (7)
[strallc:176406] Failing at address: 0x7f8e8bd48120
[strallc:176406] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8e91042520]
[strallc:176406] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8e8bd48120]
[strallc:176406] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8e8bcc8c1a]
[strallc:176406] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8e8bd683e3]
[strallc:176406] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8e8ba64a13]
[strallc:176406] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8e8bb20ce5]
[strallc:176406] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8e8c0f02c3]
[strallc:176406] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8e8c0f97f9]
[strallc:176406] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8e8c09a628]
[strallc:176406] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8e8c09dc2d]
[strallc:176406] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8e8c09dea9]
[strallc:176406] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8e916afd23]
[strallc:176406] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8e9215848f]
[strallc:176406] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8e92167d75]
[strallc:176406] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8e9a9ffda5]
[strallc:176406] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8e9aa00285]
[strallc:176406] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x561b8c50a323]
[strallc:176406] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8e921e01cb]
[strallc:176406] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8e921e6183]
[strallc:176406] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8e921e8093]
[strallc:176406] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8e921e8c57]
[strallc:176406] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests(main+0x4f)[0x561b8c4fa11f]
[strallc:176406] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8e91029d90]
[strallc:176406] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8e91029e40]
[strallc:176406] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticUnitTests(_start+0x25)[0x561b8c4fa215]
[strallc:176406] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 02 04:13 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.99e-06)

Running unit tests ...

[strallc:176413] *** Process received signal ***
[strallc:176413] Signal: Floating point exception (8)
[strallc:176413] Signal code: Invalid floating point operation (7)
[strallc:176413] Failing at address: 0x7f4c95148120
[strallc:176413] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4c9a442520]
[strallc:176413] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4c95148120]
[strallc:176413] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4c950c8c1a]
[strallc:176413] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4c951683e3]
[strallc:176413] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4c94e64a13]
[strallc:176413] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4c94f20ce5]
[strallc:176413] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4c954f02c3]
[strallc:176413] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4c954f97f9]
[strallc:176413] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4c9549a628]
[strallc:176413] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4c9549dc2d]
[strallc:176413] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4c9549dea9]
[strallc:176413] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4c9ab96d23]
[strallc:176413] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4c9b54048f]
[strallc:176413] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4c9b54fd75]
[strallc:176413] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4ca3e88da5]
[strallc:176413] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4ca3e89285]
[strallc:176413] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d809bfd273]
[strallc:176413] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4ca3d2e1cb]
[strallc:176413] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4ca3d34183]
[strallc:176413] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4ca3d36093]
[strallc:176413] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4ca3d36c57]
[strallc:176413] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55d809be895f]
[strallc:176413] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4c9a429d90]
[strallc:176413] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4c9a429e40]
[strallc:176413] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55d809be8a55]
[strallc:176413] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 02 04:13 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runThermoelasticUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.74e-06)

Running unit tests ...

[strallc:176420] *** Process received signal ***
[strallc:176420] Signal: Floating point exception (8)
[strallc:176420] Signal code: Invalid floating point operation (7)
[strallc:176420] Failing at address: 0x7f6e2a148120
[strallc:176420] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6e2f442520]
[strallc:176420] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6e2a148120]
[strallc:176420] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6e2a0c8c1a]
[strallc:176420] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6e2a1683e3]
[strallc:176420] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6e29e64a13]
[strallc:176420] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6e29f20ce5]
[strallc:176420] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6e2a4f02c3]
[strallc:176420] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6e2a4f97f9]
[strallc:176420] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6e2a49a628]
[strallc:176420] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6e2a49dc2d]
[strallc:176420] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6e2a49dea9]
[strallc:176420] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6e2ff73d23]
[strallc:176420] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6e2ffe848f]
[strallc:176420] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6e2fff7d75]
[strallc:176420] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f6e38f25540]
[strallc:176420] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55a9e7ff1c89]
[strallc:176420] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6e38ef41cb]
[strallc:176420] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6e38efa183]
[strallc:176420] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6e38efc093]
[strallc:176420] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6e38efcc57]
[strallc:176420] [20] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55a9e7fee90f]
[strallc:176420] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6e2f429d90]
[strallc:176420] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6e2f429e40]
[strallc:176420] [23] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55a9e7feea05]
[strallc:176420] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 02 04:13 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runAugLagStressUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (6.58e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.04e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.7e-05 sec)
[strallc:176427] *** Process received signal ***
[strallc:176427] Signal: Floating point exception (8)
[strallc:176427] Signal code: Invalid floating point operation (7)
[strallc:176427] Failing at address: 0x7fc318148120
[strallc:176427] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc31da42520]
[strallc:176427] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc318148120]
[strallc:176427] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc3180c8c1a]
[strallc:176427] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc3181683e3]
[strallc:176427] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc317e64a13]
[strallc:176427] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc317f20ce5]
[strallc:176427] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc3184f02c3]
[strallc:176427] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc3184f97f9]
[strallc:176427] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc31849a628]
[strallc:176427] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc31849dc2d]
[strallc:176427] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc31849dea9]
[strallc:176427] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc31e196d23]
[strallc:176427] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc31eb4048f]
[strallc:176427] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc31eb4fd75]
[strallc:176427] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc327aa9da5]
[strallc:176427] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc327aaa285]
[strallc:176427] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564bf4db1138]
[strallc:176427] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc31f2b91cb]
[strallc:176427] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc31f2bf183]
[strallc:176427] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc31f2c1093]
[strallc:176427] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc31f2c1c57]
[strallc:176427] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests(main+0x4f)[0x564bf4da779f]
[strallc:176427] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc31da29d90]
[strallc:176427] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc31da29e40]
[strallc:176427] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressUnitTests(_start+0x25)[0x564bf4da7895]
[strallc:176427] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 02 04:13 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElectrostaticsUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.19e-06)

Running unit tests ...

[strallc:176434] *** Process received signal ***
[strallc:176434] Signal: Floating point exception (8)
[strallc:176434] Signal code: Invalid floating point operation (7)
[strallc:176434] Failing at address: 0x7fcec8d48120
[strallc:176434] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcece042520]
[strallc:176434] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcec8d48120]
[strallc:176434] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcec8cc8c1a]
[strallc:176434] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcec8d683e3]
[strallc:176434] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcec8a64a13]
[strallc:176434] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcec8b20ce5]
[strallc:176434] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcec90f02c3]
[strallc:176434] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcec90f97f9]
[strallc:176434] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcec909a628]
[strallc:176434] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcec909dc2d]
[strallc:176434] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcec909dea9]
[strallc:176434] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcecf107d23]
[strallc:176434] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcecf18948f]
[strallc:176434] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcecf198d75]
[strallc:176434] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fced7acdda5]
[strallc:176434] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fced7ace285]
[strallc:176434] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e7a1d67748]
[strallc:176434] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcecf2b91cb]
[strallc:176434] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcecf2bf183]
[strallc:176434] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcecf2c1093]
[strallc:176434] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcecf2c1c57]
[strallc:176434] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55e7a1d6290f]
[strallc:176434] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcece029d90]
[strallc:176434] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcece029e40]
[strallc:176434] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55e7a1d62a05]
[strallc:176434] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 02 04:13 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElectroelasticUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.48e-06)

Running unit tests ...

[strallc:176441] *** Process received signal ***
[strallc:176441] Signal: Floating point exception (8)
[strallc:176441] Signal code: Invalid floating point operation (7)
[strallc:176441] Failing at address: 0x7f8af4948120
[strallc:176441] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8af9c42520]
[strallc:176441] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8af4948120]
[strallc:176441] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8af48c8c1a]
[strallc:176441] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8af49683e3]
[strallc:176441] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8af4664a13]
[strallc:176441] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8af4720ce5]
[strallc:176441] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8af4cf02c3]
[strallc:176441] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8af4cf97f9]
[strallc:176441] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8af4c9a628]
[strallc:176441] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8af4c9dc2d]
[strallc:176441] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8af4c9dea9]
[strallc:176441] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8afa796d23]
[strallc:176441] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8b0369848f]
[strallc:176441] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8b036a7d75]
[strallc:176441] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8b03778da5]
[strallc:176441] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8b03779285]
[strallc:176441] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5604ebf7eed3]
[strallc:176441] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8b037451cb]
[strallc:176441] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8b0374b183]
[strallc:176441] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8b0374d093]
[strallc:176441] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8b0374dc57]
[strallc:176441] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5604ebf7cf5f]
[strallc:176441] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8af9c29d90]
[strallc:176441] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8af9c29e40]
[strallc:176441] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5604ebf7d055]
[strallc:176441] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 02 04:13 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:176448] *** Process received signal ***
[strallc:176448] Signal: Floating point exception (8)
[strallc:176448] Signal code: Invalid floating point operation (7)
[strallc:176448] Failing at address: 0x7eff4d548120
[strallc:176448] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7eff52842520]
[strallc:176448] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7eff4d548120]
[strallc:176448] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7eff4d4c8c1a]
[strallc:176448] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7eff4d5683e3]
[strallc:176448] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7eff4d264a13]
[strallc:176448] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7eff4d320ce5]
[strallc:176448] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7eff4d8f02c3]
[strallc:176448] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7eff4d8f97f9]
[strallc:176448] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7eff4d89a628]
[strallc:176448] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7eff4d89dc2d]
[strallc:176448] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7eff4d89dea9]
[strallc:176448] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7eff53373d23]
[strallc:176448] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7eff533e848f]
[strallc:176448] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7eff533f7d75]
[strallc:176448] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7eff5c319540]
[strallc:176448] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x560757de5562]
[strallc:176448] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7eff5c2e81cb]
[strallc:176448] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7eff5c2ee183]
[strallc:176448] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7eff5c2f0093]
[strallc:176448] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7eff5c2f0c57]
[strallc:176448] [20] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x560757de384f]
[strallc:176448] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7eff52829d90]
[strallc:176448] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7eff52829e40]
[strallc:176448] [23] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x560757de3945]
[strallc:176448] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 02 04:13 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.09e-06)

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
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000048 s

TachoSolver: Release
====================
[Passed] (0.00072 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000216 sec)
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
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000006 s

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
[Passed] (0.00019 sec)
[strallc:176455] *** Process received signal ***
[strallc:176455] Signal: Floating point exception (8)
[strallc:176455] Signal code: Invalid floating point operation (7)
[strallc:176455] Failing at address: 0x7f309ff48120
[strallc:176455] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f30a5442520]
[strallc:176455] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f309ff48120]
[strallc:176455] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f309fec8c1a]
[strallc:176455] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f309ff683e3]
[strallc:176455] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f309fc64a13]
[strallc:176455] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f309fd20ce5]
[strallc:176455] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f30a02f02c3]
[strallc:176455] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f30a02f97f9]
[strallc:176455] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f30a029a628]
[strallc:176455] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f30a029dc2d]
[strallc:176455] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f30a029dea9]
[strallc:176455] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f30a5aafd23]
[strallc:176455] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f30a5f4048f]
[strallc:176455] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f30a5f4fd75]
[strallc:176455] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f30af9e2da5]
[strallc:176455] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f30af9e3285]
[strallc:176455] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55aa4dc04b56]
[strallc:176455] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f30a65511cb]
[strallc:176455] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f30a6557183]
[strallc:176455] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f30a6559093]
[strallc:176455] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f30a6559c57]
[strallc:176455] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55aa4dbf6fff]
[strallc:176455] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f30a5429d90]
[strallc:176455] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f30a5429e40]
[strallc:176455] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55aa4dbf70f5]
[strallc:176455] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 02 04:13 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.87e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.00021 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.38e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000113 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.18e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.46e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.07e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2e-05 sec)
[strallc:176462] *** Process received signal ***
[strallc:176462] Signal: Floating point exception (8)
[strallc:176462] Signal code: Invalid floating point operation (7)
[strallc:176462] Failing at address: 0x7fcbe6348120
[strallc:176462] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcbebc42520]
[strallc:176462] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcbe6348120]
[strallc:176462] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcbe62c8c1a]
[strallc:176462] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcbe63683e3]
[strallc:176462] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcbe6064a13]
[strallc:176462] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcbe6120ce5]
[strallc:176462] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcbe66f02c3]
[strallc:176462] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcbe66f97f9]
[strallc:176462] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcbe669a628]
[strallc:176462] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcbe669dc2d]
[strallc:176462] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcbe669dea9]
[strallc:176462] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcbec796d23]
[strallc:176462] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcbf5ca848f]
[strallc:176462] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcbf5cb7d75]
[strallc:176462] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcbf5d88da5]
[strallc:176462] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcbf5d89285]
[strallc:176462] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564a79e5cca8]
[strallc:176462] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcbf5d551cb]
[strallc:176462] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcbf5d5b183]
[strallc:176462] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcbf5d5d093]
[strallc:176462] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcbf5d5dc57]
[strallc:176462] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x564a79e53e1f]
[strallc:176462] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcbebc29d90]
[strallc:176462] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcbebc29e40]
[strallc:176462] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x564a79e53f15]
[strallc:176462] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 02 04:13 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.61e-06)

Running unit tests ...

[strallc:176469] *** Process received signal ***
[strallc:176469] Signal: Floating point exception (8)
[strallc:176469] Signal code: Invalid floating point operation (7)
[strallc:176469] Failing at address: 0x7f0e98748120
[strallc:176469] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0e9e042520]
[strallc:176469] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0e98748120]
[strallc:176469] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0e986c8c1a]
[strallc:176469] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0e987683e3]
[strallc:176469] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0e98464a13]
[strallc:176469] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0e98520ce5]
[strallc:176469] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0e98af02c3]
[strallc:176469] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0e98af97f9]
[strallc:176469] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0e98a9a628]
[strallc:176469] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0e98a9dc2d]
[strallc:176469] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0e98a9dea9]
[strallc:176469] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0e9e796d23]
[strallc:176469] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0e9f12048f]
[strallc:176469] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0e9f12fd75]
[strallc:176469] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0ea8110da5]
[strallc:176469] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0ea8111285]
[strallc:176469] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b0173e080f]
[strallc:176469] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0ea80dd1cb]
[strallc:176469] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0ea80e3183]
[strallc:176469] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0ea80e5093]
[strallc:176469] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0ea80e5c57]
[strallc:176469] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b0173dcd5f]
[strallc:176469] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0e9e029d90]
[strallc:176469] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0e9e029e40]
[strallc:176469] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b0173dce55]
[strallc:176469] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 02 04:13 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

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
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00964 sec)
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
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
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

TachoSolver: Release
====================
[Passed] (0.00549 sec)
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
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000037 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000021 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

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
[Passed] (0.0261 sec)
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
[Passed] (0.00396 sec)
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
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.549468e-12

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
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
[Passed] (0.0189 sec)

Total Time: 0.0682 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 02 04:13 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.33e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.69e-05 sec)
[strallc:176483] *** Process received signal ***
[strallc:176483] Signal: Floating point exception (8)
[strallc:176483] Signal code: Invalid floating point operation (7)
[strallc:176483] Failing at address: 0x7f6047348120
[strallc:176483] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f604c642520]
[strallc:176483] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6047348120]
[strallc:176483] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f60472c8c1a]
[strallc:176483] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f60473683e3]
[strallc:176483] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6047064a13]
[strallc:176483] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6047120ce5]
[strallc:176483] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f60476f02c3]
[strallc:176483] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f60476f97f9]
[strallc:176483] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f604769a628]
[strallc:176483] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f604769dc2d]
[strallc:176483] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f604769dea9]
[strallc:176483] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f604d173d23]
[strallc:176483] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f604d1e848f]
[strallc:176483] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f604d1f7d75]
[strallc:176483] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6056113da5]
[strallc:176483] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6056114285]
[strallc:176483] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55e38b1d474b]
[strallc:176483] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f60560e01cb]
[strallc:176483] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f60560e6183]
[strallc:176483] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f60560e8093]
[strallc:176483] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f60560e8c57]
[strallc:176483] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e38b1c429f]
[strallc:176483] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f604c629d90]
[strallc:176483] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f604c629e40]
[strallc:176483] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e38b1c4395]
[strallc:176483] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 02 04:13 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.46e-06)

Running unit tests ...

[strallc:176490] *** Process received signal ***
[strallc:176490] Signal: Floating point exception (8)
[strallc:176490] Signal code: Invalid floating point operation (7)
[strallc:176490] Failing at address: 0x7f9574f48120
[strallc:176490] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f957a242520]
[strallc:176490] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9574f48120]
[strallc:176490] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9574ec8c1a]
[strallc:176490] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9574f683e3]
[strallc:176490] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9574c64a13]
[strallc:176490] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9574d20ce5]
[strallc:176490] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95752f02c3]
[strallc:176490] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95752f97f9]
[strallc:176490] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f957529a628]
[strallc:176490] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f957529dc2d]
[strallc:176490] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f957529dea9]
[strallc:176490] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f957a8afd23]
[strallc:176490] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f957b35248f]
[strallc:176490] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f957b361d75]
[strallc:176490] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9583be2da5]
[strallc:176490] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9583be3285]
[strallc:176490] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5634c40ea888]
[strallc:176490] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f957b3e01cb]
[strallc:176490] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f957b3e6183]
[strallc:176490] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f957b3e8093]
[strallc:176490] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f957b3e8c57]
[strallc:176490] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5634c40ccaef]
[strallc:176490] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f957a229d90]
[strallc:176490] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f957a229e40]
[strallc:176490] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5634c40ccbe5]
[strallc:176490] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 02 04:13 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:176497] *** Process received signal ***
[strallc:176497] Signal: Floating point exception (8)
[strallc:176497] Signal code: Invalid floating point operation (7)
[strallc:176497] Failing at address: 0x7f582db48120
[strallc:176497] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5833442520]
[strallc:176497] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f582db48120]
[strallc:176497] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f582dac8c1a]
[strallc:176497] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f582db683e3]
[strallc:176497] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f582d864a13]
[strallc:176497] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-cdjfinwxd467dvyb4bbzi6qybuvde5tj/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f582d920ce5]
[strallc:176497] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f582def02c3]
[strallc:176497] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f582def97f9]
[strallc:176497] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f582de9a628]
[strallc:176497] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f582de9dc2d]
[strallc:176497] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-efpwuglj44nw7veom3524x4wyf3te3fu/lib/libnetcdf.so.19(nc__create+0x19)[0x7f582de9dea9]
[strallc:176497] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5833f73d23]
[strallc:176497] [12] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5833fe848f]
[strallc:176497] [13] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5833ff7d75]
[strallc:176497] [14] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f583d528da5]
[strallc:176497] [15] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f583d529285]
[strallc:176497] [16] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5623b9d93033]
[strallc:176497] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f583d4f51cb]
[strallc:176497] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f583d4fb183]
[strallc:176497] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f583d4fd093]
[strallc:176497] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pwvaf34z2t7ueqf7eltf445hlosw6azm/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f583d4fdc57]
[strallc:176497] [21] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5623b9d8abef]
[strallc:176497] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5833429d90]
[strallc:176497] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5833429e40]
[strallc:176497] [24] /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5623b9d8ace5]
[strallc:176497] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 02 04:13 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runTachoSolverUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.14e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.7433e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.861e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000067 s

ExternalInterface:: factorize time 8.2612e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000044 s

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

tacho:: solve time (10) = 0.000236224
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000002 s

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

tacho:: solve time (10) = 0.000167788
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

ExternalInterface:: analyze time 9.896e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.424e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000044 s

ExternalInterface:: factorize time 5.9505e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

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

tacho:: solve time (10) = 0.00017003
tacho:: relative error = 3.03478e-16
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

tacho:: solve time (10) = 0.000175701
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00112 sec)

Total Time: 0.0012 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 02 04:13 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests
"runMeshMapUnitTests" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.27e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0143 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0066 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00282 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00121 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00546 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.83e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.98e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00352 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00354 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00331 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00121 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00376 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00355 sec)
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
        = rel_err(1, -7.77156e-16) = 1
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 [FAILED]  (0.00127 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00382 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.226 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.74 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 9.05 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[51319,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  11.31 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 02 04:13 MST
"runMeshMapUnitTests" time elapsed: 00:00:11
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-5ijxqoj/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 02 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.7e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000645 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 02 04:13 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 02 04:13 MST
