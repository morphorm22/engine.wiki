Start testing: Nov 23 20:09 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 23 20:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.24e-06)

Running unit tests ...

[strallc:3381906] *** Process received signal ***
[strallc:3381906] Signal: Floating point exception (8)
[strallc:3381906] Signal code: Invalid floating point operation (7)
[strallc:3381906] Failing at address: 0x7f9c0eb48120
[strallc:3381906] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9c13e42520]
[strallc:3381906] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9c0eb48120]
[strallc:3381906] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9c0eac8c1a]
[strallc:3381906] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9c0eb683e3]
[strallc:3381906] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9c0e864a13]
[strallc:3381906] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9c0e920ce5]
[strallc:3381906] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9c0eef02c3]
[strallc:3381906] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9c0eef97f9]
[strallc:3381906] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9c0ee9a628]
[strallc:3381906] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9c0ee9dc2d]
[strallc:3381906] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9c0ee9dea9]
[strallc:3381906] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9c14596d23]
[strallc:3381906] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9c14f4048f]
[strallc:3381906] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9c14f4fd75]
[strallc:3381906] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9c1d88cda5]
[strallc:3381906] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9c1d88d285]
[strallc:3381906] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x556fe16d0796]
[strallc:3381906] [17] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x556fe16d21ad]
[strallc:3381906] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9c1d7321cb]
[strallc:3381906] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9c1d738183]
[strallc:3381906] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9c1d73a093]
[strallc:3381906] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9c1d73ac57]
[strallc:3381906] [22] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x556fe16a8b7f]
[strallc:3381906] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9c13e29d90]
[strallc:3381906] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9c13e29e40]
[strallc:3381906] [25] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x556fe16a8c75]
[strallc:3381906] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Nov 23 20:09 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runBLASUnitTests" start time: Nov 23 20:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.09e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (9.04e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (3.07e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.97e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.79e-06 sec)
[strallc:3381920] *** Process received signal ***
[strallc:3381920] Signal: Floating point exception (8)
[strallc:3381920] Signal code: Invalid floating point operation (7)
[strallc:3381920] Failing at address: 0x7ff9bef48120
[strallc:3381920] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff9cde42520]
[strallc:3381920] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff9bef48120]
[strallc:3381920] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff9beec8c1a]
[strallc:3381920] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff9bef683e3]
[strallc:3381920] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff9bec64a13]
[strallc:3381920] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff9bed20ce5]
[strallc:3381920] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff9bf2f02c3]
[strallc:3381920] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff9bf2f97f9]
[strallc:3381920] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff9bf29a628]
[strallc:3381920] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff9bf29dc2d]
[strallc:3381920] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff9bf29dea9]
[strallc:3381920] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff9ce070d23]
[strallc:3381920] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff9ce50148f]
[strallc:3381920] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff9ce510d75]
[strallc:3381920] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff9cf0bbda5]
[strallc:3381920] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff9cf0bc285]
[strallc:3381920] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5603595c8ca8]
[strallc:3381920] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff9cf08a1cb]
[strallc:3381920] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff9cf090183]
[strallc:3381920] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff9cf092093]
[strallc:3381920] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff9cf092c57]
[strallc:3381920] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BLASUnitTests(main+0x4f)[0x5603595c69af]
[strallc:3381920] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff9cde29d90]
[strallc:3381920] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff9cde29e40]
[strallc:3381920] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BLASUnitTests(_start+0x25)[0x5603595c6aa5]
[strallc:3381920] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.34 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 23 20:09 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElectroThermalUnitTests" start time: Nov 23 20:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.75e-06)

Running unit tests ...

[strallc:3381941] *** Process received signal ***
[strallc:3381941] Signal: Floating point exception (8)
[strallc:3381941] Signal code: Invalid floating point operation (7)
[strallc:3381941] Failing at address: 0x7f5f7f748120
[strallc:3381941] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5f84a42520]
[strallc:3381941] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5f7f748120]
[strallc:3381941] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5f7f6c8c1a]
[strallc:3381941] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5f7f7683e3]
[strallc:3381941] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5f7f464a13]
[strallc:3381941] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5f7f520ce5]
[strallc:3381941] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5f7faf02c3]
[strallc:3381941] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5f7faf97f9]
[strallc:3381941] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5f7fa9a628]
[strallc:3381941] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5f7fa9dc2d]
[strallc:3381941] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5f7fa9dea9]
[strallc:3381941] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5f850afd23]
[strallc:3381941] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5f85b5848f]
[strallc:3381941] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5f85b67d75]
[strallc:3381941] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5f8e403da5]
[strallc:3381941] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5f8e404285]
[strallc:3381941] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55837e2bb712]
[strallc:3381941] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5f85be01cb]
[strallc:3381941] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5f85be6183]
[strallc:3381941] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5f85be8093]
[strallc:3381941] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5f85be8c57]
[strallc:3381941] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55837e2b944f]
[strallc:3381941] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5f84a29d90]
[strallc:3381941] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5f84a29e40]
[strallc:3381941] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55837e2b9545]
[strallc:3381941] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Nov 23 20:09 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 23 20:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.03e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00042 sec)
[strallc:3381955] *** Process received signal ***
[strallc:3381955] Signal: Floating point exception (8)
[strallc:3381955] Signal code: Invalid floating point operation (7)
[strallc:3381955] Failing at address: 0x7f10e4348120
[strallc:3381955] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f10e9642520]
[strallc:3381955] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f10e4348120]
[strallc:3381955] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f10e42c8c1a]
[strallc:3381955] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f10e43683e3]
[strallc:3381955] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f10e4064a13]
[strallc:3381955] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f10e4120ce5]
[strallc:3381955] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f10e46f02c3]
[strallc:3381955] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f10e46f97f9]
[strallc:3381955] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f10e469a628]
[strallc:3381955] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f10e469dc2d]
[strallc:3381955] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f10e469dea9]
[strallc:3381955] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f10ea196d23]
[strallc:3381955] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f10f30c948f]
[strallc:3381955] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f10f30d8d75]
[strallc:3381955] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f10f31a9da5]
[strallc:3381955] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f10f31aa285]
[strallc:3381955] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x560be13acd6e]
[strallc:3381955] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f10f31761cb]
[strallc:3381955] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f10f317c183]
[strallc:3381955] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f10f317e093]
[strallc:3381955] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f10f317ec57]
[strallc:3381955] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x560be13a88df]
[strallc:3381955] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f10e9629d90]
[strallc:3381955] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f10e9629e40]
[strallc:3381955] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x560be13a89d5]
[strallc:3381955] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Nov 23 20:10 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.81e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000198 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000136 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.84e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (9.4e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.89e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.39e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.59e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.31e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.54e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.27e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (6.64e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000217 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (8.84e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (7.91e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (7.65e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (8.01e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (7.64e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (7.04e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (7.19e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (7.13e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.65e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (7.17e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (7.31e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (7.2e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (7.24e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (7.24e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (7.18e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (7.34e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.9e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (7e-05 sec)

Total Time: 0.00276 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.37 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 23 20:10 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.32e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000245 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.05e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000216 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00185 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000223 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00182 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000161 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.00042 sec)

Total Time: 0.00519 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.38 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 23 20:10 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runMaterialBasisUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.61e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000341 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000107 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000106 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000109 sec)

Total Time: 0.000773 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 23 20:10 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runReadDataUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.23e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.05e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.53e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.61e-05 sec)
[strallc:3381990] *** Process received signal ***
[strallc:3381990] Signal: Floating point exception (8)
[strallc:3381990] Signal code: Invalid floating point operation (7)
[strallc:3381990] Failing at address: 0x7fe6c4d48120
[strallc:3381990] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe6ca042520]
[strallc:3381990] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe6c4d48120]
[strallc:3381990] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe6c4cc8c1a]
[strallc:3381990] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe6c4d683e3]
[strallc:3381990] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe6c4a64a13]
[strallc:3381990] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe6c4b20ce5]
[strallc:3381990] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe6c50f02c3]
[strallc:3381990] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe6c50f97f9]
[strallc:3381990] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe6c509a628]
[strallc:3381990] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe6c509dc2d]
[strallc:3381990] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe6c509dea9]
[strallc:3381990] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe6cab84d23]
[strallc:3381990] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe6cb10148f]
[strallc:3381990] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe6cb110d75]
[strallc:3381990] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe6d39fbda5]
[strallc:3381990] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe6d39fc285]
[strallc:3381990] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55aac863c927]
[strallc:3381990] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe6d39c81cb]
[strallc:3381990] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe6d39ce183]
[strallc:3381990] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe6d39d0093]
[strallc:3381990] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe6d39d0c57]
[strallc:3381990] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ReadDataUnitTests(main+0x4f)[0x55aac863857f]
[strallc:3381990] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe6ca029d90]
[strallc:3381990] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe6ca029e40]
[strallc:3381990] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ReadDataUnitTests(_start+0x25)[0x55aac8638675]
[strallc:3381990] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.32 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Nov 23 20:10 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.25e-06)

Running unit tests ...

[strallc:3382011] *** Process received signal ***
[strallc:3382011] Signal: Floating point exception (8)
[strallc:3382011] Signal code: Invalid floating point operation (7)
[strallc:3382011] Failing at address: 0x7fdeef148120
[strallc:3382011] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdef4442520]
[strallc:3382011] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdeef148120]
[strallc:3382011] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdeef0c8c1a]
[strallc:3382011] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdeef1683e3]
[strallc:3382011] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdeeee64a13]
[strallc:3382011] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdeeef20ce5]
[strallc:3382011] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdeef4f02c3]
[strallc:3382011] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdeef4f97f9]
[strallc:3382011] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdeef49a628]
[strallc:3382011] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdeef49dc2d]
[strallc:3382011] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdeef49dea9]
[strallc:3382011] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdef4f73d23]
[strallc:3382011] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdef4fe848f]
[strallc:3382011] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdef4ff7d75]
[strallc:3382011] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdefdf12da5]
[strallc:3382011] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdefdf13285]
[strallc:3382011] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x559caab40b82]
[strallc:3382011] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdefdedf1cb]
[strallc:3382011] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdefdee5183]
[strallc:3382011] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdefdee7093]
[strallc:3382011] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdefdee7c57]
[strallc:3382011] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x559caab3e3df]
[strallc:3382011] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdef4429d90]
[strallc:3382011] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdef4429e40]
[strallc:3382011] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x559caab3e4d5]
[strallc:3382011] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Nov 23 20:10 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElementUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.54e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (4.92e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.7e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.86e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.34e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (3.4e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.56e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.18e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.38e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (4.25e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.25e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.8e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.45e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.92e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000318 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000304 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2.28e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (5.12e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (4.19e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.94e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.16e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000191 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (8e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.37e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.63e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.7e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (9.54e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.23e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (9.06e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.78e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.75e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.33e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.29e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.04e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (3.26e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.95e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.69e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.68e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.29e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.28e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.44e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.91e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.79e-05 sec)
[strallc:3382018] *** Process received signal ***
[strallc:3382018] Signal: Floating point exception (8)
[strallc:3382018] Signal code: Invalid floating point operation (7)
[strallc:3382018] Failing at address: 0x7f3380348120
[strallc:3382018] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f338e642520]
[strallc:3382018] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3380348120]
[strallc:3382018] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f33802c8c1a]
[strallc:3382018] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f33803683e3]
[strallc:3382018] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3380064a13]
[strallc:3382018] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3380120ce5]
[strallc:3382018] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f33806b52c3]
[strallc:3382018] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f33806be7f9]
[strallc:3382018] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f338065f628]
[strallc:3382018] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3380662c2d]
[strallc:3382018] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3380662ea9]
[strallc:3382018] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f338ecafd23]
[strallc:3382018] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f338f1ba48f]
[strallc:3382018] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f338f1c9d75]
[strallc:3382018] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f338f467da5]
[strallc:3382018] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f338f468285]
[strallc:3382018] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5591a570b9a8]
[strallc:3382018] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f338f30f1cb]
[strallc:3382018] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f338f315183]
[strallc:3382018] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f338f317093]
[strallc:3382018] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f338f317c57]
[strallc:3382018] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElementUnitTests(main+0x4f)[0x5591a56e1e9f]
[strallc:3382018] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f338e629d90]
[strallc:3382018] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f338e629e40]
[strallc:3382018] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElementUnitTests(_start+0x25)[0x5591a56e1f95]
[strallc:3382018] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runElementUnitTests" end time: Nov 23 20:10 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.00043 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000106 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.06e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.09e-05 sec)

Total Time: 0.000689 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 23 20:10 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runTensorNormUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000265 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.91e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.64e-05 sec)

Total Time: 0.000528 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 23 20:10 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (8.23e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.68e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.81e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.54e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.13e-05 sec)

Total Time: 0.000156 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.38 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 23 20:10 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runThermostaticUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.98e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.00016 sec)
[strallc:3382046] *** Process received signal ***
[strallc:3382046] Signal: Floating point exception (8)
[strallc:3382046] Signal code: Invalid floating point operation (7)
[strallc:3382046] Failing at address: 0x7f3707348120
[strallc:3382046] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f370c642520]
[strallc:3382046] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3707348120]
[strallc:3382046] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f37072c8c1a]
[strallc:3382046] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f37073683e3]
[strallc:3382046] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3707064a13]
[strallc:3382046] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3707120ce5]
[strallc:3382046] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f37076f02c3]
[strallc:3382046] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f37076f97f9]
[strallc:3382046] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f370769a628]
[strallc:3382046] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f370769dc2d]
[strallc:3382046] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f370769dea9]
[strallc:3382046] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f370d196d23]
[strallc:3382046] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f37160ba48f]
[strallc:3382046] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f37160c9d75]
[strallc:3382046] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f371619ada5]
[strallc:3382046] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f371619b285]
[strallc:3382046] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fef0e64c78]
[strallc:3382046] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f37161671cb]
[strallc:3382046] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f371616d183]
[strallc:3382046] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f371616f093]
[strallc:3382046] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f371616fc57]
[strallc:3382046] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55fef0e541ef]
[strallc:3382046] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f370c629d90]
[strallc:3382046] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f370c629e40]
[strallc:3382046] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55fef0e542e5]
[strallc:3382046] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.30 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Nov 23 20:10 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElastostaticUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.32e-06)

Running unit tests ...

[strallc:3382053] *** Process received signal ***
[strallc:3382053] Signal: Floating point exception (8)
[strallc:3382053] Signal code: Invalid floating point operation (7)
[strallc:3382053] Failing at address: 0x7f3733d48120
[strallc:3382053] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3739042520]
[strallc:3382053] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3733d48120]
[strallc:3382053] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3733cc8c1a]
[strallc:3382053] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3733d683e3]
[strallc:3382053] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3733a64a13]
[strallc:3382053] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3733b20ce5]
[strallc:3382053] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f37340f02c3]
[strallc:3382053] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f37340f97f9]
[strallc:3382053] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f373409a628]
[strallc:3382053] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f373409dc2d]
[strallc:3382053] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f373409dea9]
[strallc:3382053] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3739796d23]
[strallc:3382053] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f373a16a48f]
[strallc:3382053] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f373a179d75]
[strallc:3382053] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3742ab9da5]
[strallc:3382053] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3742aba285]
[strallc:3382053] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55dc004b6323]
[strallc:3382053] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f373a2b91cb]
[strallc:3382053] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f373a2bf183]
[strallc:3382053] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f373a2c1093]
[strallc:3382053] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f373a2c1c57]
[strallc:3382053] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55dc004a611f]
[strallc:3382053] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3739029d90]
[strallc:3382053] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3739029e40]
[strallc:3382053] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55dc004a6215]
[strallc:3382053] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Nov 23 20:10 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

[strallc:3382060] *** Process received signal ***
[strallc:3382060] Signal: Floating point exception (8)
[strallc:3382060] Signal code: Invalid floating point operation (7)
[strallc:3382060] Failing at address: 0x7f78f8d48120
[strallc:3382060] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f78fe042520]
[strallc:3382060] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f78f8d48120]
[strallc:3382060] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78f8cc8c1a]
[strallc:3382060] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78f8d683e3]
[strallc:3382060] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f78f8a64a13]
[strallc:3382060] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f78f8b20ce5]
[strallc:3382060] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f78f90f02c3]
[strallc:3382060] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f78f90f97f9]
[strallc:3382060] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f78f909a628]
[strallc:3382060] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f78f909dc2d]
[strallc:3382060] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f78f909dea9]
[strallc:3382060] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f78fe796d23]
[strallc:3382060] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f78ff16a48f]
[strallc:3382060] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f78ff179d75]
[strallc:3382060] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7907ab8da5]
[strallc:3382060] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7907ab9285]
[strallc:3382060] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x560cbf6f1273]
[strallc:3382060] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f78ff2b91cb]
[strallc:3382060] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f78ff2bf183]
[strallc:3382060] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f78ff2c1093]
[strallc:3382060] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f78ff2c1c57]
[strallc:3382060] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x560cbf6dc95f]
[strallc:3382060] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f78fe029d90]
[strallc:3382060] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f78fe029e40]
[strallc:3382060] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x560cbf6dca55]
[strallc:3382060] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runElastic_Tet10UnitTests" end time: Nov 23 20:10 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runThermoelasticUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.71e-06)

Running unit tests ...

[strallc:3382074] *** Process received signal ***
[strallc:3382074] Signal: Floating point exception (8)
[strallc:3382074] Signal code: Invalid floating point operation (7)
[strallc:3382074] Failing at address: 0x7f16d3348120
[strallc:3382074] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f16d8642520]
[strallc:3382074] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f16d3348120]
[strallc:3382074] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f16d32c8c1a]
[strallc:3382074] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f16d33683e3]
[strallc:3382074] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f16d3064a13]
[strallc:3382074] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f16d3120ce5]
[strallc:3382074] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f16d36f02c3]
[strallc:3382074] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f16d36f97f9]
[strallc:3382074] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f16d369a628]
[strallc:3382074] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f16d369dc2d]
[strallc:3382074] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f16d369dea9]
[strallc:3382074] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f16d8cafd23]
[strallc:3382074] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f16d975848f]
[strallc:3382074] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f16d9767d75]
[strallc:3382074] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f16e1fe6540]
[strallc:3382074] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x562143a4ac89]
[strallc:3382074] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f16d97e01cb]
[strallc:3382074] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f16d97e6183]
[strallc:3382074] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f16d97e8093]
[strallc:3382074] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f16d97e8c57]
[strallc:3382074] [20] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x562143a4790f]
[strallc:3382074] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f16d8629d90]
[strallc:3382074] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f16d8629e40]
[strallc:3382074] [23] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x562143a47a05]
[strallc:3382074] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.32 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Nov 23 20:10 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runAugLagStressUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.57e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (6.72e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.25e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.86e-05 sec)
[strallc:3382081] *** Process received signal ***
[strallc:3382081] Signal: Floating point exception (8)
[strallc:3382081] Signal code: Invalid floating point operation (7)
[strallc:3382081] Failing at address: 0x7f3608748120
[strallc:3382081] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f360e042520]
[strallc:3382081] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3608748120]
[strallc:3382081] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f36086c8c1a]
[strallc:3382081] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f36087683e3]
[strallc:3382081] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3608464a13]
[strallc:3382081] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3608520ce5]
[strallc:3382081] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3608af02c3]
[strallc:3382081] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3608af97f9]
[strallc:3382081] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3608a9a628]
[strallc:3382081] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3608a9dc2d]
[strallc:3382081] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3608a9dea9]
[strallc:3382081] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f360f196d23]
[strallc:3382081] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f360f83948f]
[strallc:3382081] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f360f848d75]
[strallc:3382081] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f361826cda5]
[strallc:3382081] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f361826d285]
[strallc:3382081] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f436625138]
[strallc:3382081] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f36181121cb]
[strallc:3382081] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3618118183]
[strallc:3382081] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f361811a093]
[strallc:3382081] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f361811ac57]
[strallc:3382081] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f43661b79f]
[strallc:3382081] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f360e029d90]
[strallc:3382081] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f360e029e40]
[strallc:3382081] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f43661b895]
[strallc:3382081] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Nov 23 20:10 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElectrostaticsUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.88e-06)

Running unit tests ...

[strallc:3382095] *** Process received signal ***
[strallc:3382095] Signal: Floating point exception (8)
[strallc:3382095] Signal code: Invalid floating point operation (7)
[strallc:3382095] Failing at address: 0x7f978d948120
[strallc:3382095] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9792c42520]
[strallc:3382095] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f978d948120]
[strallc:3382095] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f978d8c8c1a]
[strallc:3382095] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f978d9683e3]
[strallc:3382095] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f978d664a13]
[strallc:3382095] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f978d720ce5]
[strallc:3382095] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f978dcf02c3]
[strallc:3382095] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f978dcf97f9]
[strallc:3382095] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f978dc9a628]
[strallc:3382095] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f978dc9dc2d]
[strallc:3382095] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f978dc9dea9]
[strallc:3382095] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9793d27d23]
[strallc:3382095] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9793da948f]
[strallc:3382095] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9793db8d75]
[strallc:3382095] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f979c6ecda5]
[strallc:3382095] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f979c6ed285]
[strallc:3382095] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564aa7228748]
[strallc:3382095] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9793eb91cb]
[strallc:3382095] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9793ebf183]
[strallc:3382095] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9793ec1093]
[strallc:3382095] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9793ec1c57]
[strallc:3382095] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x564aa722390f]
[strallc:3382095] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9792c29d90]
[strallc:3382095] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9792c29e40]
[strallc:3382095] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x564aa7223a05]
[strallc:3382095] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.36 sec
----------------------------------------------------------
Test Failed.
"runElectrostaticsUnitTests" end time: Nov 23 20:10 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElectroelasticUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.31e-06)

Running unit tests ...

[strallc:3382102] *** Process received signal ***
[strallc:3382102] Signal: Floating point exception (8)
[strallc:3382102] Signal code: Invalid floating point operation (7)
[strallc:3382102] Failing at address: 0x7f2c20748120
[strallc:3382102] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2c25a42520]
[strallc:3382102] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c20748120]
[strallc:3382102] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c206c8c1a]
[strallc:3382102] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c207683e3]
[strallc:3382102] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c20464a13]
[strallc:3382102] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c20520ce5]
[strallc:3382102] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c20af02c3]
[strallc:3382102] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c20af97f9]
[strallc:3382102] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c20a9a628]
[strallc:3382102] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c20a9dc2d]
[strallc:3382102] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c20a9dea9]
[strallc:3382102] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2c260afd23]
[strallc:3382102] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2c26b3948f]
[strallc:3382102] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2c26b48d75]
[strallc:3382102] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2c2f3dada5]
[strallc:3382102] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2c2f3db285]
[strallc:3382102] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x561f7faeced3]
[strallc:3382102] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2c26be01cb]
[strallc:3382102] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2c26be6183]
[strallc:3382102] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2c26be8093]
[strallc:3382102] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2c26be8c57]
[strallc:3382102] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x561f7faeaf5f]
[strallc:3382102] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2c25a29d90]
[strallc:3382102] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2c25a29e40]
[strallc:3382102] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x561f7faeb055]
[strallc:3382102] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runElectroelasticUnitTests" end time: Nov 23 20:10 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:3382116] *** Process received signal ***
[strallc:3382116] Signal: Floating point exception (8)
[strallc:3382116] Signal code: Invalid floating point operation (7)
[strallc:3382116] Failing at address: 0x7f38cfd48120
[strallc:3382116] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f38d5042520]
[strallc:3382116] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f38cfd48120]
[strallc:3382116] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f38cfcc8c1a]
[strallc:3382116] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f38cfd683e3]
[strallc:3382116] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f38cfa64a13]
[strallc:3382116] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f38cfb20ce5]
[strallc:3382116] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f38d00f02c3]
[strallc:3382116] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f38d00f97f9]
[strallc:3382116] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f38d009a628]
[strallc:3382116] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f38d009dc2d]
[strallc:3382116] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f38d009dea9]
[strallc:3382116] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f38d5b96d23]
[strallc:3382116] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f38deaad48f]
[strallc:3382116] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f38deabcd75]
[strallc:3382116] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f38deb8b540]
[strallc:3382116] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5568e2367562]
[strallc:3382116] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f38deb5a1cb]
[strallc:3382116] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f38deb60183]
[strallc:3382116] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f38deb62093]
[strallc:3382116] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f38deb62c57]
[strallc:3382116] [20] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5568e236584f]
[strallc:3382116] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f38d5029d90]
[strallc:3382116] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f38d5029e40]
[strallc:3382116] [23] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5568e2365945]
[strallc:3382116] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Nov 23 20:10 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.29e-06)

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
             time for copying A into supernodes:                0.000752 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000808 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000044 s

TachoSolver: Release
====================
[Passed] (0.00144 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000242 sec)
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
[Passed] (0.000199 sec)
[strallc:3382123] *** Process received signal ***
[strallc:3382123] Signal: Floating point exception (8)
[strallc:3382123] Signal code: Invalid floating point operation (7)
[strallc:3382123] Failing at address: 0x7f8949348120
[strallc:3382123] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f894e842520]
[strallc:3382123] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8949348120]
[strallc:3382123] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f89492c8c1a]
[strallc:3382123] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f89493683e3]
[strallc:3382123] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8949064a13]
[strallc:3382123] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8949120ce5]
[strallc:3382123] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f89496f02c3]
[strallc:3382123] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f89496f97f9]
[strallc:3382123] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f894969a628]
[strallc:3382123] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f894969dc2d]
[strallc:3382123] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f894969dea9]
[strallc:3382123] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f894f396d23]
[strallc:3382123] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f894f93248f]
[strallc:3382123] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f894f941d75]
[strallc:3382123] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8958fbbda5]
[strallc:3382123] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8958fbc285]
[strallc:3382123] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55b92ecf8b56]
[strallc:3382123] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8958ef91cb]
[strallc:3382123] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8958eff183]
[strallc:3382123] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8958f01093]
[strallc:3382123] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8958f01c57]
[strallc:3382123] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55b92eceafff]
[strallc:3382123] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f894e829d90]
[strallc:3382123] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f894e829e40]
[strallc:3382123] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55b92eceb0f5]
[strallc:3382123] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Nov 23 20:10 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.18e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000321 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (9.54e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000158 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (6.85e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.8e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (3.32e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (3.29e-05 sec)
[strallc:3382130] *** Process received signal ***
[strallc:3382130] Signal: Floating point exception (8)
[strallc:3382130] Signal code: Invalid floating point operation (7)
[strallc:3382130] Failing at address: 0x7f4545b48120
[strallc:3382130] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f454b442520]
[strallc:3382130] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4545b48120]
[strallc:3382130] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4545ac8c1a]
[strallc:3382130] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4545b683e3]
[strallc:3382130] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4545864a13]
[strallc:3382130] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4545920ce5]
[strallc:3382130] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4545ef02c3]
[strallc:3382130] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4545ef97f9]
[strallc:3382130] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4545e9a628]
[strallc:3382130] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4545e9dc2d]
[strallc:3382130] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4545e9dea9]
[strallc:3382130] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f454c596d23]
[strallc:3382130] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f454cc3548f]
[strallc:3382130] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f454cc44d75]
[strallc:3382130] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4555657da5]
[strallc:3382130] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4555658285]
[strallc:3382130] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55685e383ca8]
[strallc:3382130] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f45554fd1cb]
[strallc:3382130] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4555503183]
[strallc:3382130] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4555505093]
[strallc:3382130] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4555505c57]
[strallc:3382130] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55685e37ae1f]
[strallc:3382130] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f454b429d90]
[strallc:3382130] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f454b429e40]
[strallc:3382130] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55685e37af15]
[strallc:3382130] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.30 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressCriterionUnitTests" end time: Nov 23 20:10 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.74e-06)

Running unit tests ...

[strallc:3382137] *** Process received signal ***
[strallc:3382137] Signal: Floating point exception (8)
[strallc:3382137] Signal code: Invalid floating point operation (7)
[strallc:3382137] Failing at address: 0x7fa13cf48120
[strallc:3382137] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa142842520]
[strallc:3382137] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa13cf48120]
[strallc:3382137] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa13cec8c1a]
[strallc:3382137] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa13cf683e3]
[strallc:3382137] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa13cc64a13]
[strallc:3382137] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa13cd20ce5]
[strallc:3382137] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa13d2f02c3]
[strallc:3382137] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa13d2f97f9]
[strallc:3382137] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa13d29a628]
[strallc:3382137] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa13d29dc2d]
[strallc:3382137] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa13d29dea9]
[strallc:3382137] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa143396d23]
[strallc:3382137] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa14406e48f]
[strallc:3382137] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa14407dd75]
[strallc:3382137] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa14ca37da5]
[strallc:3382137] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa14ca38285]
[strallc:3382137] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5634529db80f]
[strallc:3382137] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa14c8dd1cb]
[strallc:3382137] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa14c8e3183]
[strallc:3382137] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa14c8e5093]
[strallc:3382137] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa14c8e5c57]
[strallc:3382137] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5634529d7d5f]
[strallc:3382137] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa142829d90]
[strallc:3382137] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa142829e40]
[strallc:3382137] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5634529d7e55]
[strallc:3382137] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Nov 23 20:10 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.31e-06)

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
             time for copying A into supernodes:                0.008382 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.008452 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000019 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.0201 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000016 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000009 s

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
[Passed] (0.00742 sec)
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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000043 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000042 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000043 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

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
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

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
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000019 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000043 s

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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000033 s
             total time spent:                                  0.000040 s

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
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000043 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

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
[Passed] (0.0227 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000016 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000007 s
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
[Passed] (0.00476 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000015 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.00474 sec)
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
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000021 s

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.549468e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000043 s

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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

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
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000048 s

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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.510462e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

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
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000047 s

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
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.816955e-12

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
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000049 s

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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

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
             time for numeric solve:                            0.000027 s
             total time spent:                                  0.000028 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000034 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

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
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000048 s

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
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
[Passed] (0.023 sec)

Total Time: 0.0829 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.46 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 23 20:10 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.38e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (8.52e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.85e-05 sec)
[strallc:3382158] *** Process received signal ***
[strallc:3382158] Signal: Floating point exception (8)
[strallc:3382158] Signal code: Invalid floating point operation (7)
[strallc:3382158] Failing at address: 0x7f2795148120
[strallc:3382158] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f279a442520]
[strallc:3382158] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2795148120]
[strallc:3382158] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f27950c8c1a]
[strallc:3382158] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f27951683e3]
[strallc:3382158] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2794e64a13]
[strallc:3382158] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2794f20ce5]
[strallc:3382158] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f27954f02c3]
[strallc:3382158] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f27954f97f9]
[strallc:3382158] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f279549a628]
[strallc:3382158] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f279549dc2d]
[strallc:3382158] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f279549dea9]
[strallc:3382158] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f279af96d23]
[strallc:3382158] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f279b51248f]
[strallc:3382158] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f279b521d75]
[strallc:3382158] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f27a3f3cda5]
[strallc:3382158] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f27a3f3d285]
[strallc:3382158] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55d7f840374b]
[strallc:3382158] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f27a3f091cb]
[strallc:3382158] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f27a3f0f183]
[strallc:3382158] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f27a3f11093]
[strallc:3382158] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f27a3f11c57]
[strallc:3382158] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55d7f83f329f]
[strallc:3382158] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f279a429d90]
[strallc:3382158] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f279a429e40]
[strallc:3382158] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55d7f83f3395]
[strallc:3382158] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.33 sec
----------------------------------------------------------
Test Failed.
"runElastostaticTotalLagrangianUnitTests" end time: Nov 23 20:10 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.66e-06)

Running unit tests ...

[strallc:3382165] *** Process received signal ***
[strallc:3382165] Signal: Floating point exception (8)
[strallc:3382165] Signal code: Invalid floating point operation (7)
[strallc:3382165] Failing at address: 0x7f78fbf48120
[strallc:3382165] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7901242520]
[strallc:3382165] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f78fbf48120]
[strallc:3382165] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78fbec8c1a]
[strallc:3382165] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78fbf683e3]
[strallc:3382165] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f78fbc64a13]
[strallc:3382165] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f78fbd20ce5]
[strallc:3382165] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f78fc2f02c3]
[strallc:3382165] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f78fc2f97f9]
[strallc:3382165] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f78fc29a628]
[strallc:3382165] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f78fc29dc2d]
[strallc:3382165] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f78fc29dea9]
[strallc:3382165] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7901996d23]
[strallc:3382165] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f790232048f]
[strallc:3382165] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f790232fd75]
[strallc:3382165] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f790ac6bda5]
[strallc:3382165] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f790ac6c285]
[strallc:3382165] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ba45c39888]
[strallc:3382165] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f790ab111cb]
[strallc:3382165] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f790ab17183]
[strallc:3382165] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f790ab19093]
[strallc:3382165] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f790ab19c57]
[strallc:3382165] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55ba45c1baef]
[strallc:3382165] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7901229d90]
[strallc:3382165] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7901229e40]
[strallc:3382165] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55ba45c1bbe5]
[strallc:3382165] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 23 20:10 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.36e-06)

Running unit tests ...

[strallc:3382172] *** Process received signal ***
[strallc:3382172] Signal: Floating point exception (8)
[strallc:3382172] Signal code: Invalid floating point operation (7)
[strallc:3382172] Failing at address: 0x7f7340d48120
[strallc:3382172] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7346642520]
[strallc:3382172] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7340d48120]
[strallc:3382172] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7340cc8c1a]
[strallc:3382172] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7340d683e3]
[strallc:3382172] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7340a64a13]
[strallc:3382172] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7340b20ce5]
[strallc:3382172] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f73410f02c3]
[strallc:3382172] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f73410f97f9]
[strallc:3382172] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f734109a628]
[strallc:3382172] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f734109dc2d]
[strallc:3382172] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f734109dea9]
[strallc:3382172] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7346d96d23]
[strallc:3382172] [12] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7347e3148f]
[strallc:3382172] [13] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7347e40d75]
[strallc:3382172] [14] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f73506c9da5]
[strallc:3382172] [15] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f73506ca285]
[strallc:3382172] [16] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55c293e55033]
[strallc:3382172] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7347eb91cb]
[strallc:3382172] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7347ebf183]
[strallc:3382172] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7347ec1093]
[strallc:3382172] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7347ec1c57]
[strallc:3382172] [21] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55c293e4cbef]
[strallc:3382172] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7346629d90]
[strallc:3382172] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7346629e40]
[strallc:3382172] [24] /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55c293e4cce5]
[strallc:3382172] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.31 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Nov 23 20:10 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runTachoSolverUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.24e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.0555e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.681e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000088 s

ExternalInterface:: factorize time 0.000104823
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000042 s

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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000194103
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

tacho:: solve time (10) = 0.000138523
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

ExternalInterface:: analyze time 8.212e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.458e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000047 s

ExternalInterface:: factorize time 5.9312e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000003 s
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

tacho:: solve time (10) = 0.000134891
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000009 s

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

tacho:: solve time (10) = 0.000128989
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.001 sec)

Total Time: 0.0011 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.35 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 23 20:10 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests
"runMeshMapUnitTests" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.25e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0127 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00693 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00338 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00133 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00632 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (8.49e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.43e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00415 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00416 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00412 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00146 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00445 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.0042 sec)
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
 [FAILED]  (0.0016 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00435 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.258 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (9.91 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 10.3 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[58011,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  12.64 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 23 20:10 MST
"runMeshMapUnitTests" time elapsed: 00:00:12
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-4gdwaun/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 23 20:10 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.6e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000109 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.4e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.000599 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 23 20:10 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 23 20:10 MST
